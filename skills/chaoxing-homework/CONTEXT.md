# `chaoxing-homework`（作业与测验）· 交接文档

> 给接手本模块的开发者或 AI Agent 看的实测上下文说明。

## 项目背景

超星学习通自动化项目拆分出的作业 Skill（姊妹 Skill：`chaoxing-course` 负责课程视频/挂课，`chaoxing-exam` 负责考试卷）。

沿革：
- 原始项目：QQ 机器人（Yuki），NoneBot2 + OpenClaw 架构，OCR 用 Ollama + Qwen2.5-VL
- 2026-09-22：移除 Ollama 依赖（模型自带视觉能力，截图直读）
- 2026-09-24：迁移到 ZCode 内置浏览器（browser-use 插件 IAB）；与课程 Skill 分离；新增章节测验（小练习）分支

## 三兄弟 Skill（2026-10-17 更新）

| Skill | 范围 | 页面 |
|---|---|---|
| `chaoxing-course` | 课程视频/挂课 | `studentstudy` |
| **`chaoxing-homework`** | 作业、章节测验 | `doHomeWorkNew` |
| `chaoxing-exam` | 考试卷 | `reVersionTestStartNew` |

> ⚠️ 考试**不是**作业的同构体。实测有三处致命差异：选项显示字母≠data 值、切题必须调 `getTheNextQuestion(1)`、一次只渲染 1 题。遇到「考试」标签点开的试卷，转 `chaoxing-exam`，不要套用本文档的 DOM 假设。

## DSH 环境（2026-10-17 实测）

DSH 没有 ZCode 的 In-App Browser：
- 用 `playwright-core` 起可见 Chrome：`launchPersistentContext(profile, {headless:false, args:[--remote-debugging-port=9333, ...]})`
- 之后每次 `chromium.connectOverCDP("http://127.0.0.1:9333")`
- 坑：profile 参数不能再塞 `--user-data-dir`；沙箱禁止写系统 TEMP；长任务用后台 job；`readyState=interactive` / 文本空白多为整页跳转中途，重读即可

详细写法见 [`../chaoxing-exam/SKILL.md`](../chaoxing-exam/SKILL.md)「DSH 适配层」。

## 视觉兜底规则（与 `chaoxing-exam` 统一）

命中任一即切「截图 → 读图」，不再硬啃 DOM：
1. 反爬/风控：`safefilter` 全屏 iframe、`detect.chaoxing.com` 跳转、冻结遮罩、图形验证码
2. 语序明显错误：读出的文本语义错乱/字序不对
3. `font-cxsecret` 生效（`@font-face` 含 `cxsecret`）
4. 题干含图片/公式/表格

视觉只解决「读得对不对」，不解决「填得对不对」——无论是否用视觉，仍 `MUST` 回读已选选项 / `#answer<qid>` 校验写入。

## 两类答题入口

1. **分支 A**：「作业」标签的教师布置作业（作业列表 → 答题页）
2. **分支 B**：章节内嵌测验（章节检测/综合练习）—— `doHomeWorkNew` 页面

两者的答题页大概率同构（均 `doHomeWorkNew`），但入口链完全不同。

## 实测发现（2026-09-24）

### 环境要点
- ZCode In-App Browser（`agent.browsers.get("iab")`），`mcp__node_repl__js` 驱动
- 每 cell 新 JS 内核：先 bootstrap，再 `tabs.list()` → `tabs.get(id)`
- `domSnapshot` 自动展开 iframe；顶层 locator 不穿透 iframe，iframe 内定位必须 `frameLocator`
- 被 DOM 覆盖的元素 click 会超时：`force: true`
- `waitForLoadState` 只支持 `domcontentloaded` / `load`，`networkidle` 被拒

### 入口链
1. 门户 `i.chaoxing.com/base` → 课程卡链接：  
   `mooc1/visit/stucoursemiddle?courseid=&clazzid=&cpi=&ismooc2=1&v=2`
2. 自动 302 → `mooc2-ans/mycourse/stu?...&enc=…`
   - 主内容 iframe id 按课程模板变（`frame_content-zj` / `-hd`）→ 动态发现
   - ⚠️「任务」标签是课堂活动（签到/选人），不是作业/任务点，别用它
   - 「作业」标签：GUI 点击，`getByRole("link",{name:"作业",exact:true})`（`exact` 必须加，防误中 iframe 里的作业标题）
3. 章节树（找章节测验用）：
   - 内联脚本 `var enc`（每门课独立）/ `var cpi`
   - `.chapter_item` / `.posCatalog_select` 的 `id="cur<knowledgeId>"`
   - 测验章节标题关键词：测验/练习/测试/**检测**（部分课程称「章节检测」）
   - `.jobUnfinishCount` = 未完成任务数
4. 直连章节学习页：  
   `mooc1/mycourse/studentstudy?chapterId=&courseId=&clazzid=&cpi=&enc=&mooc2=1&hidetype=0&fanyaVersion=0`  
   知识卡在 `#iframe`（`knowledge/cards?num=N`）；fresh load 默认 `num=0`，测验可能在更高 `num` 卡（改 `src` 的 `num` 参数切卡）

### 分支 A：作业列表结构（示例课程实测）
- 标题「`<教师> - <班级>`」+「大雅相似度分析」抄袭检测提示
- 筛选 radio 全部/已完成/未完成 + 计数「2/21」
- 列表项 link「`<作业名> ; <已完成|未交>`」，已完成带「智能分析」外链
- 实测某课程有 13 项未交
- 考试标签结构相同

### 分支 B：章节测验入口链（示例课程「章节检测」实测，只读未作答）

```text
知识卡
  └─ iframe[src*="ananas/modules/work"]（class 为空是特征；data JSON: workid / worktype="workA" / title / jobid）
       └─ 内部 #frame_content src = mooc-ans/api/work?api=1&workId=…&jobid=…&knowledgeid=…&ktoken=…&enc=…&utenc=…
            └─ 自动转跳 mooc-ans/work/doHomeWorkNew?…（标题「做作业」）
```

agent 不需要手拼任何测验 URL。

### ⚠️ 字体反复制 `font-cxsecret`（重大坑，已截图验证）
- 题干/选项容器带 `.font-cxsecret` 类；`@font-face` 为 base64 内嵌 TTF
- DOM `innerText` 全是假字（「屘代中国半殖屔地」），渲染字形完全正确
- **唯一可靠提取 = 截图 + 模型读图**；不要解码字体映射
- 无 `.font-cxsecret` 的文本可正常 DOM 读取

### 答题页结构（`doHomeWorkNew`）
- 头部：「章节测验」+ 状态「待完成」+ 题量/满分
- `.TiMu[data=题号]` 容器；`.Zy_TItle` 题干（`.font-cxsecret.fontLabel`）
- A/B/C/D 圆形选项；判断题同构；底部「暂时保存」「提交」

### 超星图片防盗链/CORS（结论不变）
- `p.ananas.chaoxing.com` 直接 fetch → 403；`canvas.toDataURL` → tainted
- 唯一可行：元素截图（渲染像素，浏览器有 cookie）→ 模型读图
- 务必禁止 AI 自己发挥 fetch/canvas/evaluate 取图（历史实测屡次翻车）

## 已废弃（勿再引用）
- OpenClaw browser 工具语法 → 已换 IAB API
- Ollama + Qwen2.5-VL OCR → 模型直读截图
- Chrome CDP / DevToolsActivePort / sharp / BROWSER_PROFILE / CDP_PORT

## 测试状态

### 已验证（2026-09-24）
- [x] 登录态判定、门户→课程→章节直连链路（两门课、两种模板）
- [x] 作业/考试列表页结构与切签点击
- [x] 章节测验入口链全链路 + `font-cxsecret`（截图验证）
- [x] 答题页 DOM 结构（`.TiMu`/选项/按钮）

### 待办
- [ ] 分支 B 实际作答/提交流程（选项点击、暂时保存、提交确认、次数限制）
- [ ] 分支 A 作业答题页与 `doHomeWorkNew` 同构性确认
- [ ] 图片题与 `font-cxsecret` 叠加场景
- [ ] 简答题答案质量与大雅相似度检测的交互

## 文件结构

```text
chaoxing-homework/
├── SKILL.md       — 技能定义
└── CONTEXT.md     — 本文档
```

## 语言策略（保留）

中英混合：流程/交互中文，硬规则英文（`NEVER`/`MUST`）——英文约束词遵循度高。

## 后续开发方向

1. 找一节有「章节检测」的课，完整走一遍作答→暂存→提交流程（先小题量试）
2. 作业标签答题页实测，确认与 `doHomeWorkNew` 同构
3. 提交前必须用户确认（防误提交）；`NEVER auto-retry submission`
