# `chaoxing-exam`（考试卷）· 交接文档

> 给接手本模块的开发者或 AI Agent 看的实测上下文说明。

## 项目背景

超星学习通自动化项目拆分出的考试 Skill。姊妹 Skill：
- `chaoxing-course`：课程视频/挂课
- `chaoxing-homework`：作业与章节测验

沿革：
- 2026-09-24：作业/测验链路在 ZCode IAB 上打通
- 2026-10-17：首次在 **DSH 环境**跑通完整考试链路（没有内置浏览器，改用 `playwright-core` + CDP 驱动可见 Chrome）；新增本 Skill

## 环境（DSH）

DSH 与 ZCode 的差异：
- ZCode：`agent.browsers.get("iab")`，`mcp__node_repl__js` 驱动，有内嵌面板
- DSH：**无内置浏览器**。可用工具只有 pwsh / 文件读写 / web；浏览器能力靠 `playwright-core` 自己起可见 Chrome

落地方式（工作区 `.cxbot/`）：
- `npm install playwright-core` → 装在本工作区，不用系统 TEMP
- `launch.mjs`：`launchPersistentContext(profile, {headless:false, args:[chrome路径, --remote-debugging-port=9333, ...]})`
- 其它脚本：`chromium.connectOverCDP("http://127.0.0.1:9333")`

踩过的坑：
- `launchPersistentContext` 的 `profile` 参数不能再塞 `--user-data-dir`（直接报错）
- 沙箱禁止写系统 TEMP，临时文件一律放工作区
- 首次启动可能因配置报错，改完要重启整个 Chrome 进程
- 长任务（采集 120 题）必须后台 job，否则单次调用超时

## 完整操作链路（2026-10-17 实测，示例课程）

### 0. 起点
用户直接在浏览器打开了考试说明页：
`/exam-ans/exam/test/examcode/examnotes?courseId=&classId=&examId=&cpi=`  
标题「考试」，只有考试信息 + 我已阅读并同意 + 进入考试

### 1. 进入考试
```js
document.querySelector(".face_agreement").click();   // 勾选
document.querySelector("#startBtn").click();         // 弹 #confirmEnterWin
document.querySelector("#tabIntoexam2").click();     // 弹窗内「进入考试」
```
→ 跳 `reVersionTestStartNew?courseId=&classId=&tId=&id=&p=1&tag=1&enc=&cpi=&openc=`

### 2. 答题页结构
- 左侧：姓名/学号/题量/满分/考试时间 + `#timer` 倒计时
- 中间：**一次只渲染 1 题**（`.questionLi` 只 1 个）
  - `.type_tit`：题型标题（一、单选题 / 二、多选题 / 三、判断题）
  - `h3.mark_name`：题号 + 分数 + 题干（题干在 `div[style*=overflow]` 内）
  - `.stem_answer > .answerBg`：选项容器
- 右侧：`.topicNumber_list > li` 题号导航（`li.class` 含 `active` = 已作答）

### 3. 切题
```js
window.getTheNextQuestion(1);   // 保存当前题 + 跳 start+1
[...document.querySelectorAll(".topicNumber_list li")]
  .find(l => l.innerText.trim() === "31").click();   // 跳任意题
```
⚠️ 用 Playwright 的 `page.click(".nextDiv a")` 会整页重载、不前进（实测坑）

### 4. 采集
逐题读 `.questionLi` → 推进 → 落盘 `all.json`  
每题字段：`cur`(侧栏题号) / `qid` / `numLabel` / `typeTit` / `stem` / `opts[{shown,value,text,multi}]` / `textInputs`  
全卷 120 题约 5–6 分钟（每题 2.6s）

中断风险：批次超时后起点会丢，第二批曾落在 87 而非 56，造成 35 题缺口 → 用侧栏 `cur` 定位补采 + 按题号去重合并。

## ⚠️ 三处致命差异（本次调试最大收获）

### A. 选项显示字母 ≠ `data` 值（最重要）
每道题选项 `data` 随机乱序。实测：
```text
#1  A→A  B→C  C→B  D→D
#2  A→C  B→D  C→B  D→A
#41 A→C  B→B  C→D  D→A  E→E
#62 A→C  B→D  C→F  D→A  E→E  F→B
```
判断题 `data` 是 `"true"`/`"false"`，同样乱序。  
→ 必须先建 `shown→value` 映射，按显示字母或已验证口径点选；直接用字母当 `data` 值会大面积错。

### B. 判断题的 `value` 是字符串，不是字母
首轮把 `"false"` 当答案值 `.split("")` 拆成 `f/a/l/s/e`，导致 40 道判断题全部没写进去。  
→ 判断题整体当做一个值处理。

### C. 多选题结构与拼接
- span class 是 `num_option_dx`，不是 `num_option`
- 没有 `.answer_p`，文本是同级 `div` → 首轮提取直接崩
- 答案按**点击顺序**拼（#80 得 `ADC` 而非排序的 `ACD`），校验要用集合比较

## 数据流

```text
crawl → all.json → 模型作答 → answers.json(显示字母/T/F)
      → 映射换算 → plan.json(真实 value) → 写入 → filllog.json
      → 回读 → verify.json
```
落盘全部在 `.cxbot/`，可追溯。

## ☠️ 事故复盘：一次考试只得 56 分

这次不是知识问题，是**工具映射 bug**。

### 现象
140 题（单选60·多选30·填空30·判断20），写满、两轮「校验通过」，交卷 56 分。

### 根因
写入脚本用 **`data` 值** 匹配选项，而答案本身是 **显示字母**：
```js
// 错误：把「显示 A」当成 data="A"
const should = wanted.includes(s.getAttribute("data"));
```
该卷每个选项显示字母与 `data` 值乱序（Q1: `A→B, B→D, C→C, D→A`）。本意选「A」，实际点中 `data="A"` 即**显示 D**。

### 损失量化
- 单选 60 题：**45 题点错位置**，仅 15 题巧合正确
- 多选 30 题：**15 题点错**
- 判断 20 题：正确（`true`/`false` 直接匹配，不受乱序影响）
- 填空 30 题：正确（直接输入文本）

### 为什么「校验」没拦住
`filllog` 与 `verify` 都用同一套 `data` 逻辑比对，**错得一致 ⇒ 互相印证为正确**。校验口径必须独立于作答口径。

### 正确做法
- 作答与写入统一用 **显示字母**（`.num_option` 的 `innerText`）
- 回读校验也读**显示字母的选中态**，而非 `#answer<qid>` 的 `value`
- 交卷前抽样人工核对 3–5 题：屏幕选中项是否就是想要的文字

### 附加发现
- 该卷 4 个题号区各自从 1 编号（60/30/30/20），按文本找题号在第 60 题后失效；必须**按分区索引定位**
- 考后 `/exam/test/look` 只显示总分，无答案对照（本卷「不允许查看」）
- 考试不可重考：再次访问 `examnotes` 会被 302 到成绩页

## 失分归因（另一场 70 分）

已知事实：
- 120 题全部写入，`filllog` 120/120 一致
- 独立回读 `verify` 120/120 一致，无空答案
- 侧栏全部显示已作答

所以失分不在「没填上/填错位置」，只能在下面两处：
1. **答案质量（主要嫌疑）**：多选题策略偏「宁可多选凑满」，若平台是「多选即零分」，这类题会整题丢分；判断题有大量否定式题干（不正确的是/不包括/不属于），可能成批判反。
2. **提交链路未观测**：本次没有执行交卷，交卷弹窗/未答题校验没看到。→ 「答案已写入」不等于「已提交」，下次必须观测结果页。

无法回看页面，以上为推断。若平台能给答卷解析/错题导出，应优先做误差归因，把结论回灌到本文件——比猜测有价值得多。

## 视觉兜底规则

启用条件（命中任一即切截图+读图，不要继续硬啃 DOM）：
1. 反爬/风控：`safefilter` 全屏 iframe、`detect.chaoxing.com` 跳转、冻结遮罩 `#freezePage2`、图形验证码
2. **语序明显错误**：DOM 文本读出来语义错乱/字序不对
3. 字体混淆生效：容器有 `font-cxsecret`，`@font-face` 含 `cxsecret`
4. 题干含图片/公式/表格

判定混淆有无（快速）：
```js
[...document.styleSheets].some(ss => {
  try { return [...ss.cssRules].some(r => r.type === 5 && /cxsecret/i.test(r.cssText)); }
  catch { return false; }
});
```
本卷无命中、文本通顺 → DOM 提取即可。

注意：视觉解决「读得对不对」，不解决「填得对不对」。无论是否用视觉，`MUST` 仍校验写入结果。

## 已废弃（勿再引用）
- OpenClaw browser 工具语法
- Ollama + Qwen2.5-VL OCR
- 「考试标签结构同作业」的轻量判断 → 实际有三处致命差异，见上

## 测试状态

### 已验证（2026-10-17）
- [x] 说明页 → 进入考试 → 答题页全链路
- [x] 逐题采集 120 题（单选40/多选40/判断40）
- [x] `shown→value` 映射、判断字符串值、多选 `num_option_dx`
- [x] 写入 120/120、回读 120/120
- [x] 实测得分 70（失分归因见上）

### 待办
- [ ] 交卷弹窗与结果页交互
- [ ] 多选题评分规则确认（少选是否给部分分）
- [ ] 有 `font-cxsecret` 的考试卷实测
- [ ] 图片题/公式题截图路径

## 文件结构

```text
chaoxing-exam/
├── SKILL.md       — 技能定义
└── CONTEXT.md     — 本文档
```

## 语言策略（保留）

中英混合：流程/交互中文，硬规则英文（`NEVER`/`MUST`）。

## 后续开发方向

1. 先拿一份答卷解析/错题导出，做误差归因，修正答题策略
2. 走完一次含交卷的完整流程，把弹窗与结果页固化
3. 把「反爬 → 视觉兜底」做成自动检测函数，命中即自动截图
