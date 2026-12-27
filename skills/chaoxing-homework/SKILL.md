---
name: chaoxing-homework
description: "Automate 超星学习通 (i.chaoxing.com) homework & quizzes (作业/章节测验/小练习) in ZCode's in-app browser: pull task entries from page DOM, extract questions (screenshot-read for font-obfuscated text and images), answer with the current AI model, fill with human-like pacing, and submit with confirmation. Use when: user asks to do homework/assignments/quizzes, 学习通答案/章节检测 on chaoxing/超星/学习通."
triggers:
  - 超星作业
  - 学习通作业
  - 完成作业
  - 学习通测验
  - 超星测验
  - 章节检测
  - 学习通答案
  - 超星答案
  - chaoxing homework
  - 自动做作业
---

# 超星学习通 · 作业与测验

## 概述

在 ZCode 内置浏览器（In-App Browser）中自动化超星的答题任务。**两类入口，两套链路**：

- **分支 A：作业标签的作业**——教师在课程「作业」标签布置的作业/测验
- **分支 B：章节测验（小练习）**——章节内嵌的「章节检测/综合练习」等（doHomeWorkNew 页面）

通用流程：入口拉取 → 题目提取（截图读图 + 字体混淆文本必须截图读）→ 当前模型作答 → 模拟真人节奏填写 → 提交确认。

核心设计：**入口直连**（URL/凭证从 DOM 拉取，少点击）；**人机配合**（登录、验证码由人工完成）；**无外部 OCR**（多模态模型直读截图）。

> **考试卷请转 chaoxing-exam**。用户在「考试」标签点开的试卷（`reVersionTestStartNew`）
> 与作业**有三处致命差异**：选项显示字母≠真实 data 值、切题必须调 `getTheNextQuestion(1)`、
> 一次只渲染 1 题。详见姊妹 skill `chaoxing-exam`。

## 浏览器选择（按 agent 环境适配）

本 skill 的**流程逻辑与浏览器工具解耦**：根据当前 agent 的浏览器能力选择对应工具，下文命令以 ZCode 为默认写法，其他环境按等价能力映射。

| 运行环境 | 浏览器工具 |
|----------|-----------|
| **ZCode**（本 skill 默认） | browser-use 插件 In-App Browser：`agent.browsers.get("iab")`，经 `mcp__node_repl__js` 驱动（API 见下） |
| **DSH** | 无内置浏览器 → `playwright-core` 起可见 Chrome（`--remote-debugging-port=9333`），之后每次 `connectOverCDP`。完整写法见 `chaoxing-exam/SKILL.md`「DSH 适配层」 |
| **OpenClaw** | 内置 browser 工具（`browser open / act kind=…` 语法，迁移对照见 CONTEXT.md） |
| **其他 agent** | 等价映射：DOM 快照→accessibility snapshot、frame 内定位→frame locator、页面 JS→evaluate、元素截图→screenshot |

**工具选择原则（硬要求）：**
1. MUST be visible to the user — 登录、验证码都需要人在浏览器面板上亲手操作（人机配合是本 skill 的硬依赖）
2. MUST support: iframe 穿透读取/定位、页面 JS 执行、元素或页面截图（截图是题目提取的必经路径）
3. 同一环境内不要中途更换浏览器工具；会话间 cookie 不共享，换工具意味着重新登录

## 运行环境

- **浏览器**：ZCode In-App Browser（`agent.browsers.get("iab")`），通过 `mcp__node_repl__js` 驱动
- **面板可见性**：浏览器面板必须保持打开可见（截图依赖可见表面）
- 当前对话模型自带多模态能力，无需任何外部 OCR 服务

## Browser API 速查

每次 `mcp__node_repl__js` 调用都是全新 JS 内核，**每个 cell 都要先跑 bootstrap**：

```js
const browserPluginRoot =
  process.env.ZCODE_PLUGIN_ROOT ?? process.env.CLAUDE_PLUGIN_ROOT;
const { join } = await import("node:path");
const { pathToFileURL } = await import("node:url");
const browserClientUrl = pathToFileURL(
  join(browserPluginRoot, "scripts", "browser-client.mjs"),
).href;
const { setupBrowserRuntime } = await import(browserClientUrl);
await setupBrowserRuntime({ globals: globalThis });

const browser = await agent.browsers.get("iab");
// 逻辑批开始前：先 browser.tabs.list() 全量返回模型，再按 id/url 匹配 tabs.get(id)
```

| 用途 | 写法 |
|------|------|
| 打开/导航 | `agent.browsers.open(url)`（同站复用标签）或 `tab.goto(url)` |
| 等待加载 | `tab.goto()` 后必须 `await tab.playwright.waitForLoadState({ state: "domcontentloaded" })`；**networkidle 被拒绝**；等待上限 3000ms |
| 读页面 | `await tab.playwright.domSnapshot()`——AI/ARIA 树，**自动展开 iframe 内容** |
| 定位（跨 iframe） | iframe 内元素必须 `tab.playwright.frameLocator("<iframe选择器>").getByRole(...)`；顶层 locator 不穿透 iframe |
| 动作 | `locator.click()/fill()`；被覆盖元素 `click({ force: true })` |
| 页面 JS | `tab.playwright.evaluate(fn)`（顶层 frame）；frame 内用 `frameLocator(...).locator("body").evaluate(fn)` |
| 截图 | 先读 `agent.documentation.get("screenshots")`；`tab.screenshot()` 必须同 cell `nodeRepl.emitImage(...)` 发出 |

**每 cell 结束把观察结果作为最终表达式返回给模型。**

## 人机配合总则

**HUMAN-IN-THE-LOOP PROTOCOL — the agent must hand these to the user and wait:**

1. **登录**：agent 只负责打开 `https://i.chaoxing.com/base`；跳到 `passport2.chaoxing.com/login` 时让用户在侧边栏面板手动输入账号密码/验证码。
   - **NEVER store credentials (username, password) in any file. Discard immediately after use.**
2. **验证码 / 风控弹窗**：检测到即通知用户在侧边栏完成，agent 轮询等待恢复信号后继续。
   - **NEVER attempt to read, solve, bypass, or automate any captcha or risk-control challenge.**
3. 提交前告知用户，等确认（用户说「全自动」可跳过确认）。

Cookie 有效期较长，重复使用通常已登录（快照标题为「个人空间」即已登录）。

## 入口拉取策略（ENTRY PULL）

### L1 门户 → 课程

`i.chaoxing.com/base` 的课程列表在 iframe 中，快照可直接读到每门课的链接：

```
https://mooc1.chaoxing.com/visit/stucoursemiddle?courseid=<CID>&clazzid=<CLID>&cpi=<CPI>&ismooc2=1&v=2
```

### L2 课程页 → 「作业」标签

`goto` 上面的 URL 自动 302 到 `mooc2-ans.chaoxing.com/mooc2-ans/mycourse/stu?…&enc=…`。
顶部导航（JS 切签）：AI助教(或AI工作台)/任务/章节/讨论/作业/考试/…

- ⚠️ **「任务」标签不是作业/任务点**——它是课堂活动列表（签到/选人）。别用它找作业
- 点 `getByRole("link", { name: "作业", exact: true })`（exact 必须加，防误中 iframe 里的作业标题）
- **主内容 iframe 的 id 按课程模板变化**（实测 `frame_content-zj`、`frame_content-hd`）——**动态发现，禁止写死**

### 章节树定位测验章节（分支 B 用）

点「章节」标签后，章节列表 iframe 加载 `mooc2-ans/mycourse/studentcourse`，可一次拉全：

```js
const all = [...document.querySelectorAll("script:not([src])")].map(s => s.textContent).join("\n");
const enc = all.match(/var\s+enc\s*=\s*"([^"]+)"/)[1];
const cpi = all.match(/var\s+cpi\s*=\s*(\d+)/)[1];
// 章节条目 id="cur<knowledgeId>"（去 cur 前缀）+ 标题
```

- 测验章节标题关键词：**测验 / 练习 / 测试 / 检测**（部分课程称「章节检测」，正则别漏「检测」）
- 节点 `.jobUnfinishCount` = 未完成任务数
- 每门课 enc **各自独立**，不能跨课复用

### L3 直连章节学习页（分支 B 用）

```
https://mooc1.chaoxing.com/mycourse/studentstudy?chapterId=<knowledgeId>&courseId=<CID>&clazzid=<CLID>&cpi=<CPI>&enc=<ENC>&mooc2=1&hidetype=0&fanyaVersion=0
```

学习页的知识卡在 `#iframe`（`mooc-ans/knowledge/cards?…&num=<N>`）内；fresh load 默认 num=0，测验可能在更高 num 卡（改 src 的 `num` 参数切卡，切后等 3–5 秒）。

## 分支 A：作业标签的作业

### 列表结构（2026-09-24 实测）

- 标题：`<教师> - <班级>`；顶部提示「提交的作业将经过大雅相似度分析，请勿抄袭」
- 筛选 radio：全部/已完成/未完成；计数「2/21」
- 列表项：`link "<作业名> ; <已完成|未交>"`，已完成项带「智能分析」外链；底部分页
- 考试标签结构相同

### 答题页（⚠️ 待实测）

> 2026-09-24 各在修课程暂无可做作业；结构大概率与分支 B 的 doHomeWorkNew 同构，进入后**先 snapshot 验证再操作**。

### CRITICAL IMAGE RULE — READ BEFORE HANDLING ANY IMG ELEMENT

> The chaoxing image server (`p.ananas.chaoxing.com`) enforces anti-hotlinking and has NO CORS headers.
> Direct fetch → 403; `canvas.toDataURL()` → tainted canvas; `fetch()` in page JS → CORS blocked.
> **The ONLY working method is capturing rendered pixels** (the browser holds session cookies):
> element screenshot → current multimodal model reads the PNG.
>
> - NEVER use an `image`-style tool with a chaoxing URL.
> - NEVER use `evaluate` to fetch, draw, or export images via canvas.
> - NEVER attempt any creative workaround for image extraction.
> - If the element screenshot fails, SKIP the image and tell the user.

### 填写节奏

逐题填写：题间随机 5–15 秒；填空题逐字符输入（50–100ms/字符）。
**MUST NOT fill all answers at once. Simulate human pacing with random delays.**

## 分支 B：章节测验（小练习，章节内嵌）

### 入口链（2026-09-24 示例课程实测；全部从 DOM 拉取，无需手拼 URL）

```
章节学习页 (studentstudy，按 L3 直连)
  └─ #iframe 知识卡 (knowledge/cards?num=N)
       └─ iframe[src*="ananas/modules/work"]            ← 测验附件壳（class 为空是特征）
            data JSON: { workid, worktype:"workA", title, jobid:"work-<workid>" }
            └─ 内部 #frame_content（src = mooc-ans/api/work?api=1&workId=…&jobid=…
                   &knowledgeid=…&ktoken=…&enc=…&utenc=…）  ← 全套凭证都在这
                 └─ 自动转跳 mooc-ans/work/doHomeWorkNew?…    ← 真正答题页（标题「做作业」）
```

嵌套 frame 定位：

```js
const work = tab.playwright.frameLocator("#iframe")
  .frameLocator('iframe[src*="modules/work"]')
  .frameLocator("#frame_content");
```

### 答题页结构（doHomeWorkNew，实测）

- 头部：标题「章节测验」+ 状态（`待完成`/已完成）+ `题量: 3 满分: 100.0`
- 题目容器：`.TiMu[data=<题号>]`；题干区 `.Zy_TItle` → `.font-cxsecret.fontLabel`
- 选项：A/B/C/D 圆形按钮 + 文本；判断题同构
- 底部按钮：`暂时保存` / `提交`

### ⚠️ CRITICAL TEXT RULE — font-cxsecret 字体反复制

题干和选项的 **DOM 文本是乱码**（如「屘代中国半殖屔地…」）：页面用 base64 内嵌的自定义字体 `@font-face font-cxsecret` 做码点置换，`innerText`/`textContent` 全是假字，但**渲染出的字形完全正确**（已截图实测验证）。

> - NEVER trust `.innerText`/`textContent` inside `.font-cxsecret` containers.
> - The ONLY reliable extraction is element/viewport **screenshot → multimodal model reads the image**.
> - Do NOT attempt to decode the font mapping (cmap/glyph diffing) — unnecessary and fragile.
> - Questions WITHOUT `.font-cxsecret` class may be read from DOM normally.

### 视觉兜底：何时必须切截图

DOM 文本提取是默认路径，但**命中以下任一条件必须立刻改用「截图 → 读图」**，不要继续硬啃 DOM：

1. **反爬/风控**：出现 `safefilter` 全屏 iframe、`detect.chaoxing.com` 跳转、冻结遮罩、图形验证码
2. **语序明显错误**：DOM 读出来语义错乱、字序不对、或通顺但明显不是原题
3. 字体混淆生效（`.font-cxsecret` + `@font-face` 含 `cxsecret`）
4. 题干含图片、公式、表格

快速判定有无混淆：

```js
[...document.styleSheets].some(ss => { try { return [...ss.cssRules]
  .some(r => r.type === 5 && /cxsecret/i.test(r.cssText)); } catch { return false; } });
```

> 视觉解决「读得对不对」，**不解决「填得对不对」**。
> 无论是否启用视觉，仍 MUST 回读题目区内已选选项 / `#answer<qid>` 校验写入结果。

## 作答与提交

1. **答案生成**：提取的题目交给当前对话模型推理
   - 选择题：选项字母（A/B/C/D）；判断题：「对」/「错」；填空：内容；简答：50–200 字
2. **提交前**：把答案清单给用户确认（「全自动」模式可跳过）
3. **提交**：点提交 → 处理确认弹窗 → 报告结果
   - **NEVER auto-retry submission (prevent duplicate submissions). Tell the user the error.**
4. **清理**：删除本次为读题落盘的截图临时文件

答案格式示例：

```
第1题 (选择题): B
第2题 (填空题): 光合作用
第3题 (判断题): 对
```

## 错误处理

| 情况 | 处理 |
|------|------|
| 未登录（跳 passport2） | 打开页面让用户手动登录，等待确认 |
| 找不到元素 | 重新 domSnapshot，按快照事实重建 locator；同一 locator 失败后禁止原样重试 |
| 截图超时/失败 | 等待数秒重试一次；仍失败跳过该题并告知用户，**不得**改走 fetch/canvas |
| 验证码/风控弹窗 | 通知用户人工完成，轮询等待恢复 |
| 提交失败 | **NEVER auto-retry submission**，报告用户 |

## 待验证清单

- [ ] 分支 A 作业答题页 DOM（与分支 B doHomeWorkNew 同构性确认）
- [ ] 分支 B 实际作答/提交流程（选项点击、暂时保存、提交确认弹窗、多次尝试限制）
- [ ] 图片题与 font-cxsecret 叠加场景（截图路径相同，预计无额外风险）
- [ ] 简答题答案质量与大雅相似度检测的交互
