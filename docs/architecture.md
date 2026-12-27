# 设计规范与跨 Skill 架构

三个 Skill（`chaoxing-course`、`chaoxing-homework`、`chaoxing-exam`）共享一套统一的工程原则，但在具体页面解析与交互上严格隔离。

## 1. 四大核心原则

1. **入口直连（Entry Pull）**  
   尽量从页面 DOM 与内联脚本提取 `courseid`、`clazzid`、`cpi`、`enc` 等参数并直接拼接目标 URL 跳转，减少易受遮挡/改版影响的 UI 点击。注意：每门课的 `enc` 各自独立，不可跨课复用。
2. **人机配合（Human-in-the-Loop）**  
   登录、图形验证码、风控验证（`safefilter` / `detect.chaoxing.com` / `#freezePage2`）、以及正式提交/交卷决策，始终交由用户在可见浏览器中确认或完成。
3. **视觉兜底（Visual Fallback）**  
   不依赖外部 OCR 服务，利用当前多模态模型直读截图。凡命中风控/混淆/图片公式/语序异常任一信号，立即切换截图读图。
4. **浏览器工具解耦**  
   流程逻辑与底层浏览器 API 分离，按运行环境映射到等价能力。

## 2. 浏览器适配矩阵

| 能力 | ZCode (IAB) | DSH (Playwright + CDP) | 通用 Agent |
|---|---|---|---|
| 启动/连接 | `agent.browsers.get("iab")` | `launchPersistentContext` + `connectOverCDP` | 可见浏览器会话 |
| DOM 快照 | `tab.playwright.domSnapshot()` | accessibility / DOM evaluate | accessibility snapshot |
| 跨 iframe 定位 | `tab.playwright.frameLocator(...)` | `page.frameLocator(...)` | frame locator |
| 执行页面 JS | `evaluate(fn)` | `evaluate(fn)` | JS evaluate |
| 截图读图 | `tab.screenshot()` + `emitImage` | `page.screenshot(...)` | element / viewport screenshot |

### 硬要求
- 浏览器必须对用户**可见**（否则无法完成人机配合）。
- 同一会话内**不要中途切换浏览器工具**（Cookie 不共享）。
- 等待加载仅使用 `domcontentloaded` / `load`，不使用易被拒绝或卡死的 `networkidle`。

## 3. 统一视觉兜底触发条件

命中以下任一条件时，**立即停止解析 DOM 文本**，转为「截图 → 多模态读图」：

1. **反爬 / 风控**：出现 `safefilter` 全屏 iframe、`detect.chaoxing.com` 跳转、冻结遮罩 `#freezePage2`、图形验证码。
2. **语序明显错误**：DOM 读出的文本语义错乱、字序异常或明显不是正常题干。
3. **字体混淆生效**：容器带 `.font-cxsecret` 且样式表 `@font-face` 包含 `cxsecret`。
4. **富媒体题目**：题干或选项含图片、公式、表格。

> 视觉只解决「读得对不对」，**不解决「填得对不对」**。写入后仍必须做独立回读校验。

## 4. 语言策略

三个 Skill 的 `SKILL.md` 均采用中英混合写法：
- **流程与交互说明**：使用中文，便于阅读和维护；
- **硬性约束规则**：使用英文大写关键词（`NEVER` / `MUST` / `MUST NOT`），实测模型对英文约束词的遵循度更高。

## 5. 演进沿革

- 早期：QQ 机器人（NoneBot2 + OpenClaw 架构），使用 Ollama + Qwen2.5-VL 做 OCR
- 2026-09-22：移除外部 OCR 依赖，切换为模型原生视觉直读截图
- 2026-09-24：迁移至 ZCode In-App Browser，拆分为 `chaoxing-course` 与 `chaoxing-homework`
- 2026-10-17：在 DSH 环境通过 `playwright-core` + CDP 跑通完整考试链路，独立拆出 `chaoxing-exam` 并统一视觉兜底规则
