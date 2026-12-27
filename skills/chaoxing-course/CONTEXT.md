# `chaoxing-course`（课程视频/挂课）· 交接文档

> 给接手本模块的开发者或 AI Agent 看的实测上下文说明。

## 项目背景

超星学习通自动化项目拆分出的课程 Skill（姊妹 Skill：`chaoxing-homework` 负责作业/章节测验，`chaoxing-exam` 负责考试卷）。

沿革：
- 原始项目：QQ 机器人（Yuki），NoneBot2 + OpenClaw 架构，browser 工具语法为 `browser open/act kind=…`，OCR 用 Ollama + Qwen2.5-VL
- 2026-09-22：移除 Ollama 依赖（模型自带视觉能力，截图直读）
- 2026-09-24：迁移到 ZCode 内置浏览器（browser-use 插件 IAB），确立「入口直连 + 人机配合」两条主线；与作业 Skill 分离

## 实测发现（2026-09-24）

### 环境要点
- ZCode In-App Browser（`agent.browsers.get("iab")`），`mcp__node_repl__js` 驱动
- 每 cell 新 JS 内核：先 bootstrap（`browser-client.mjs`），再 `tabs.list()` → `tabs.get(id)`
- `domSnapshot` 自动展开 iframe；但顶层 locator 不穿透 iframe，iframe 内定位必须 `frameLocator`（第一个坑）
- `waitForLoadState` 只支持 `domcontentloaded` / `load`，`networkidle` 被拒
- 被覆盖的元素（章节行覆盖层、播放大按钮）click 会超时：`force: true` 或直接调 `video.play()`

### 入口链（直连）
1. 门户 `i.chaoxing.com/base`（iframe 内课程卡）  
   → `mooc1/visit/stucoursemiddle?courseid=&clazzid=&cpi=&ismooc2=1&v=2`
2. 自动 302 → `mooc2-ans/mycourse/stu?...&enc=…`
   - 主内容 iframe id 按课程模板变（`frame_content-zj` / `-hd`）→ 动态发现
   - 「任务」标签是课堂活动（签到/选人），不是章节任务点
3. 章节列表 iframe（`…/mycourse/studentcourse`）：
   - `.chapter_item` / `.posCatalog_select` 的 `id="cur<knowledgeId>"`
   - 内联脚本 `var enc="…"`（每门课独立）+ `var cpi=…`
   - 左侧目录 `.jobUnfinishCount` = 未完成任务数
4. 直连章节学习页：  
   `mooc1/mycourse/studentstudy?chapterId=&courseId=&clazzid=&cpi=&enc=&mooc2=1&hidetype=0&fanyaVersion=0`

### 学习页结构与播放
- `#iframe` → `mooc-ans/knowledge/cards?...&num=N`（知识卡，`num` 切卡）
- fresh load 默认 `num=0`（可能是 PDF 卡），视频在更高 `num` 卡
- 视频：`iframe.ans-insertvideo-online`（attr: `objectid` / `mid` / `data` JSON）
  - video.js 7：`<video id="video_html5_api">`，实例 `videojs.getPlayer("video")`
- 播放：`evaluate` 里 `video.muted = true; video.play()`；`AbortError` 重试（1.2s × 3）
- 进度上报：`GET /mooc-ans/multimedia/log/a/<personid>/<enc>?clazzId=&playingTime=&duration=&clipTime=…`（约每分钟）
- 完成判定：`playingTime >= duration`
- 播放器配置 `enableFastForward` / `enableSwitchWindow` 来自 `data` JSON
- `.vjs-marker` = 弹题插问点（有 marker 的视频中途弹题）

### 续播与中断（实测）
- 重开页面视频从 0 开始，不自动续播（已看时段由 `clipTime` 记账不丢）
- 页面被导航离开 = 播放停；用户随时会手动操作侧边栏（实测 tab 被用户导航到 `i.mooc.chaoxing.com/space/index`、手动暂停过）
- agent 动手前先 `tabs.list()` 核对 URL、读当前播放状态

### 「是否在线」弹窗机制（读源码确认）
- 每 30 秒 JSONP 心跳 `detect.chaoxing.com/api/monitor`（`#detectUrl` 脚本驱动）
- `status=false` 三选一：
  1. 整页重定向 `detect.chaoxing.com/api/monitor_temp`（验证页，人工过）
  2. `#freezePage2` 冻结遮罩 + 暂停所有视频 + kaptcha 图形验证码（`/kaptcha-img/code` → 人工填 → `/kaptcha-img/ajaxValidate2` → 新 `enc` → `reloadAndSetNewJs` 重新挂监控）—— `check_vercode.js`
  3. `safefilter` 全屏 iframe `antispiderShowVerify.ac?app=1` —— `ajax-unlock.js`
- 另有每日时长上限弹窗（videojs-ext「本次学习时长已达上限」）
- 全部人工处理；agent 只做 检测 → 通知 → 轮询恢复 → 继续，**绝对不要自动破验证码/风控**

## 视觉兜底规则（2026-10-17 统一）

命中任一切「截图 → 读图」确认实际界面：
1. 反爬/风控：`safefilter` 全屏 iframe、`monitor_temp` 跳转、`#freezePage2`、验证码
2. DOM 状态与画面不一致（进度不动、遮罩 `isShow` 为假但明显挡页）
3. 语序明显错误 / 文本不可读

视觉只用来看清状态并告知用户该点什么。**NEVER** 用视觉读/破验证码，**NEVER** 替用户完成在线检测。

## DSH 环境（2026-10-17）

DSH 无内置浏览器，用 `playwright-core` + CDP 起可见 Chrome，写法见 [`../chaoxing-exam/SKILL.md`](../chaoxing-exam/SKILL.md)「DSH 适配层」。

## 已废弃（勿再引用）
- OpenClaw browser 工具语法 → 已换 IAB API
- Ollama + Qwen2.5-VL OCR → 模型直读截图
- Chrome CDP / DevToolsActivePort / sharp / BROWSER_PROFILE / CDP_PORT（旧架构残留方案）

## 测试状态

### 已验证（2026-09-24）
- [x] 登录态判定、门户→课程→章节直连链路（两门课、两种模板）
- [x] 视频 iframe 定位、静音 API 播放、进度上报抓包、`AbortError` 重试
- [x] 在线监控三形态源码分析
- [x] `num` 切卡、章节树全量拉取（示例课程 66 节）

### 待办
- [ ] 后台标签播放是否持续（被用户导航打断未得出结论）
- [ ] 倍速对时长记录的影响
- [ ] freeze/kaptcha 弹窗实操截图（依赖服务端触发）
- [ ] `monitor_temp` 页面交互细节
- [ ] 多视频/多卡章节自动续播稳定性
- [ ] 弹题插问（marker）视频实测——答题部分可转 `chaoxing-homework`

## 文件结构

```text
chaoxing-course/
├── SKILL.md       — 技能定义
└── CONTEXT.md     — 本文档
```

## 语言策略（保留）

中英混合：流程/交互中文，硬规则英文（`NEVER`/`MUST`）——英文约束词遵循度高。

## 后续开发方向

1. 实际挂一门课跑完监控循环，重点等 freeze 弹窗真实触发
2. 保持浏览器面板可见且停留在视频标签（后台/切窗行为待测）
3. 可扩展能力：多课队列、断点续挂（记录 `chapterId + num + playingTime`）
