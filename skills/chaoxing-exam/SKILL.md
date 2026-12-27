---
name: chaoxing-exam
description: "Automate 超星学习通 (i.chaoxing.com) exams (考试/测验卷) in a visible browser: enter via exam notes page, crawl all questions one-by-one, resolve the shuffled option-label→answer-value mapping, fill answers, verify by re-reading, and hand off the submit decision to the user. Use when: user asks to 做考试/考试答题/刷考试 on chaoxing/超星/学习通, or hands over an already-opened exam page."
triggers:
  - 超星考试
  - 学习通考试
  - 帮我考试
  - 考试答题
  - 做考试
  - chaoxing exam
---

# 超星学习通 · 考试

## 概述

在**可见浏览器**里完成超星的考试卷（`reVersionTestStartNew` 页面）。与作业 skill 同构但**有三处致命差异**：选项显示字母≠真实答案值、切题必须走 JS 函数、一次只渲染 1 题。

流程：进入考试 → 逐题采集（全卷）→ 模型作答 → 按映射填写 → 回读校验 → **交卷由用户确认**。

## 与姊妹 skill 的关系

| skill | 范围 | 页面 |
|-------|------|------|
| chaoxing-course | 课程视频/挂课 | studentstudy 知识卡 |
| chaoxing-homework | 作业、章节测验 | doHomeWorkNew |
| **chaoxing-exam**（本 skill） | 考试卷 | `exam-ans/exam/test/reVersionTestStartNew` |

## 浏览器选择（按 agent 环境适配）

| 运行环境 | 浏览器工具 |
|----------|-----------|
| **DSH** | 无内置浏览器 → 用 `playwright-core` 驱动可见 Chrome（CDP），见「DSH 适配层」 |
| **ZCode** | In-App Browser：`agent.browsers.get("iab")` |
| **其他 agent** | 等价映射：DOM 快照→a11y snapshot、frame 定位、evaluate、截图 |

**硬要求：**
1. MUST be visible to the user — 登录、验证码、风控都要人手动过
2. MUST 能执行页面 JS（本 skill 的切题与写入都依赖 evaluate）
3. 同一会话内不要换浏览器工具（cookie 不共享）

## DSH 适配层（2026-10-17 实测）

DSH 没有 ZCode 的 IAB，用真实 Chrome + CDP：

```js
// 1) 启动：playwright-core 起持久化上下文（保留登录 cookie）
const ctx = await chromium.launchPersistentContext("./chrome-profile", {
  executablePath: "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe",
  headless: false,
  viewport: null,
  args: ["--start-maximized", "--remote-debugging-port=9333",
         "--remote-allow-origins=*", "--disable-blink-features=AutomationControlled"],
});

// 2) 后续每次：连回同一实例
const browser = await chromium.connectOverCDP("http://127.0.0.1:9333");
const page = [...browser.contexts()[0].pages()].pop();
```

**注意（都是踩过的坑）：**
- `launchPersistentContext` 的 profile 参数**不要**再塞 `--user-data-dir`，会直接报错
- 沙箱禁止写系统 TEMP：工作目录放到工作区的 `.cxbot/` 之类路径
- 读页面时若 `document.readyState === "interactive"` 或计时显示空白，说明抓到了整页跳转的中途，等 3–4s 重读，不要判页面坏了
- 后台跑长任务（采集 120 题约 5–6 分钟）用后台 job，不要阻塞单次调用

## 入口链

### L1 考试说明页（用户通常会直接给这个页面）

```
https://mooc1.chaoxing.com/exam-ans/exam/test/examcode/examnotes?courseId=&classId=&examId=&cpi=
```

页面只有：考试名称、时长、时间范围、说明、「我已阅读并同意」勾选、「进入考试」。

```js
// 勾选（注意 className 不变，别用 class 判断是否已勾选）
document.querySelector(".face_agreement").click();
// 进入考试 → 弹确认框
document.querySelector("#startBtn").click();        // 弹窗 #confirmEnterWin
document.querySelector("#tabIntoexam2").click();    // 弹窗里的「进入考试」
```

⚠️ **计时从进入开始走，离开页面不停**。信息没采集完、没准备好之前，不要替用户点进入。

### L2 答题页

```
https://mooc1.chaoxing.com/exam-ans/exam/test/reVersionTestStartNew
  ?courseId=&classId=&tId=&id=&p=1&tag=1&enc=&cpi=&openc=&newMooc=true
```

**一次只渲染 1 道题**（`.questionLi` 只有 1 个）。切题靠 URL 的 `start` 参数。

## ⚠️ 三处致命差异（必读）

### 1. 选项显示字母 ≠ 真实答案值（最高优先级）

每道题的选项 `data` 属性是**随机乱序**的：

```html
<!-- 页面显示 B，但真实值是 C -->
<span data="C" qid="…" class="... num_option fl">B</span>
```

判断题更隐蔽：`data="true"` / `data="false"`，同样可能乱序。

> **MUST** 先把「显示字母 → data 值」提取成映射，作答后按 **data 值** 找选项点击。
> **NEVER** 直接用显示字母当答案值。

第 1 题实例：`A→A, B→C, C→B, D→D`；第 2 题：`A→C, B→D, C→B, D→A`。

### 2. 切题必须调 `getTheNextQuestion(1)`

```js
window.getTheNextQuestion(1);   // 先 submitForm 保存当前题，再跳 start+1
```

> **NEVER** 用 Playwright 的 `page.click(".nextDiv a")`——实测会触发整页重载，
> 未保存、题目不前进、卡在第 1 题。**只认页面内 evaluate 调函数。**

跳任意题：点右侧题号列表 `.topicNumber_list li`（文本为题号）。

### 3. 三种题型结构不同

| 题型 | 选项 span class | 选项文本容器 | 值 |
|------|----------------|-------------|-----|
| 单选 | `num_option` | `.answer_p` | A/B/C/D |
| 多选 | `num_option_dx` | **无 `.answer_p`**，是同级 `div` | A/B/C/D/E/F |
| 判断 | `num_option` | `.answer_p > p`（对/错） | `true` / `false` |

多选题容器 class 仍是 `.answerBg`，但**必须**同时查 `.num_option, .num_option_dx`。

## 数据流（核心）

```
逐题采集 ──► all.json        每题 {cur, qid, numLabel, stem, opts[{shown,value,text,multi}]}
    │
    ├─► 模型作答 ──► answers.json     以「显示字母」作答，判断题为 T/F
    │
    ├─► 映射换算 ──► plan.json          shown→value；多选按显示顺序拼接
    │
    ├─► 写入 ──────► filllog.json       逐题比对 #answer<qid> 是否等于期望值
    │
    └─► 回读校验 ──► verify.json        重新逐题读取页面选中态，独立复核
```

### 采集（每题约 2.6s）

```js
const q = document.querySelector(".questionLi");
const qid = q.getAttribute("data");
const stem = q.querySelector("h3.mark_name div[style*='overflow']")?.innerText.trim();
const opts = [...q.querySelectorAll(".answerBg")].map(b => {
  const span = b.querySelector(".num_option, .num_option_dx");
  const txt = b.querySelector(".answer_p") || b.querySelector("div");
  return { shown: span.innerText.trim(), value: span.getAttribute("data"),
           text: txt.innerText.trim(),
           multi: /addMultipleChoice/.test(b.getAttribute("onclick") || "") };
});
const cur = document.querySelector(".topicNumber_list li.current")?.innerText.trim();
```

> 用 `cur`（侧栏当前题号）当题号，不要用数组下标——中断后补采下标会错位。

### 写入（⚠️ 按“显示字母”匹配，MUST NOT 按 data 匹配）

> **这是本项目最贵的一次事故（一次 140 题考试只得 56 分）。**
> 原因是写入时把「显示字母」直接当 `data` 值去匹配：答案本意选显示 A，
> 却点中了 `data="A"` 的那个选项——而它显示的是 D。
> 结果单选 60 题有 **45 题点错位置**，多选 30 题错 15 题。
> 题干/答案本身没错，**全毁在这一个映射上**。

**正确写法：答案一律用「显示字母」，落点用 shown 匹配。**

```js
// wanted = ["A","C"] 表示「显示为 A 和 C 的选项」，不是 data 值
const boxes = [...q.querySelectorAll(".answerBg")];
for (const b of boxes) {
  const s = b.querySelector(".num_option, .num_option_dx");
  const shown = s.innerText.trim();              // ← 用显示字母
  const isSel = /check_answer/.test(s.className);
  const should = wanted.includes(shown);
  if (should && !isSel) b.click();
  if (!should && isSel) b.click();
}
```

**判断/填空题不受乱序影响：**
- 判断题的 data 是整串 `"true"`/`"false"`，与选项文本一一对应，可直连；
  但**不要 `.split("")`**（会拆成 f/a/l/s/e）
- 填空题是直接输入文本，不涉及选项映射

**校验必须按显示态比对：**

```js
// 回读时读「哪些 shown 带 check_answer」，与 wanted 比集合
const got = [...q.querySelectorAll(".answerBg")]
  .filter(b => /check_answer/.test(b.querySelector(".num_option,.num_option_dx").className))
  .map(b => b.querySelector(".num_option,.num_option_dx").innerText.trim());
```

> ⚠️ **反例警示：只校验 `#answer<qid>` 的 value 是无效校验。**
> 事故中 filllog/verify 全部“通过”，因为写入和校验都用了同一套 data 值逻辑，
> 错得一致 ⇒ 互相印证为“正确”。**校验口径必须与作答口径独立**
> （作答用显示字母，校验也看显示字母的选中态）。

### 多选题拼接顺序

平台按**点击顺序**拼接（实测第 80 题显示 ABE → 得到 `ADC`，而非排序后的 `ACD`）。
校验时**按集合比较**，不要按字符串相等比较。

## 作答策略

1. 单选/判断：逐题推理，给出显示字母
2. **多选题要保守**：多选一个即可能整题零分。没有强依据排除干扰项时，宁可少选也不要凑满
3. 判断题注意否定式题干（「不正确的是」「不包括」「不属于」）
4. 全部答完 → 回读校验 → 把答案清单和剩余时间给用户 → **等用户确认再交卷**

## 视觉兜底（重要）

本 skill 默认走 DOM 文本提取。但**遇到以下情况必须立刻启用截图 + 读图**，不要继续硬啃 DOM：

1. **反爬/风控**：出现 `safefilter` 全屏 iframe、`detect.chaoxing.com` 跳转、冻结遮罩、图形验证码
2. **语序明显错误**：DOM 文本读出来通顺但语义错乱、或字序/字符明显不对
3. **字体混淆生效**：容器带 `font-cxsecret`，`@font-face` 里有 `cxsecret` —— 此时 innerText 全是假字，只有渲染字形正确
4. 题干里出现图片、公式、表格

```js
await page.screenshot({ path: "q.png", clip: {...} });   // 或整页
// 然后用视觉模型读 q.png
```

> 判定「有没有混淆」的快速方法：
> `[...document.styleSheets] → cssRules → rule.type===5 && /cxsecret/i.test(rule.cssText)`
> 无命中且文本通顺 = 明文，走 DOM 即可。
>
> 但 **NEVER** 因为有视觉能力就跳过 `#answer<qid>` 的写入校验——视觉解决「读得对不对」，
> 不解决「填得对不对」。

## 交卷

```js
document.querySelector("a.confirmClose")?.click();   // onclick="singleQuesLimitTimeConfirm(1)"
```

> **MUST** 交卷前把答案清单 + 剩余时间告知用户并等待确认。
> **NEVER** 自动重试交卷（防重复提交）。交卷后必须观测到结果页才算完成——
> 「答案已写入」**不等于**「已提交」。

## 错误处理

| 情况 | 处理 |
|------|------|
| 未登录（跳 passport2） | 打开页面让用户手动登录，等待确认 |
| 计时显示空白 / readyState=interactive | 整页跳转中途，等 3–4s 重读 |
| 点下一题不前进 | 确认用的是 `getTheNextQuestion(1)`，不是 click |
| 多选提取报错 | 补 `.num_option_dx` 选择器与无 `.answer_p` 的兜底 |
| 采集中断 | 用侧栏 `cur` 定位重采，按题号去重合并 |
| 反爬/验证码/风控 | **立即停手**，通知用户人工处理，轮询恢复 |
| 语序明显错乱 | 切视觉（截图读题），不要勉强解析文本 |

## 已验证记录（2026-10-17，示例课程）

- 120 题：单选 40（1.0 分）、多选 40（0.7–0.8）、判断 40（0.7–0.8），满分 100
- 全卷采集约 5–6 分钟；填写约 6 分钟
- 该卷**无 font-cxsecret 混淆**，DOM 文本明文可读
- 写入校验 120/120 一致；回读校验 120/120 一致
- 实测得分 70 —— 见 CONTEXT.md「失分归因」，主要怀疑答案质量（多选题策略）而非写入失败

## 待验证清单

- [ ] 交卷弹窗与结果页的完整交互（本次未观测）
- [ ] 多选题评分规则（少选是否得部分分、多选是否零分）
- [ ] 有 font-cxsecret 混淆的考试卷实测
- [ ] 图片题/公式题在考试页的截图路径
