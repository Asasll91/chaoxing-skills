# 大学牲全自动学习通

> **Chaoxing Skills** · 超星学习通（`i.chaoxing.com`）AI Agent 自动化技能包

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Skills: 3](https://img.shields.io/badge/Skills-3-success.svg)
![Platform: i.chaoxing.com](https://img.shields.io/badge/Platform-i.chaoxing.com-orange.svg)
![Mode: Human--in--the--Loop](https://img.shields.io/badge/Mode-Human--in--the--Loop-purple.svg)

一套面向 **超星学习通 / 泛雅平台（`i.chaoxing.com`）** 的 AI Agent 自动化技能包（脱敏版）。  
遵循 **「入口直连 + 人机配合 + 视觉兜底 + 浏览器工具解耦」** 的统一设计，将差异最大的三类页面拆分为三个互不重叠的独立 Skill，避免跨页面套用 DOM 假设导致的踩坑。

---

## 分类导航

按业务场景划分为三个独立模块，可按需单独安装或组合使用：

| 分类 | Skill | 适用场景 | 核心页面 / 路由 | 核心策略 | 状态 |
|---|---|---|---|---|---|
| 📹 **课程学习** | [`chaoxing-course`](skills/chaoxing-course/SKILL.md) | 视频 / 文档任务点（挂课、刷课） | `mycourse/studentstudy` 知识卡 | 章节直连 + `video.js` API 播放 + 日志校验 + 在线检测监控 | 链路已验证 |
| 📝 **作业与测验** | [`chaoxing-homework`](skills/chaoxing-homework/SKILL.md) | 教师布置作业、章节内嵌测验（小练习 / 章节检测） | `work/doHomeWorkNew` | 双入口拉取 + 截图直读抗字体混淆 + 拟人节奏填写 | 入口与结构已验证 |
| 📋 **正式考试** | [`chaoxing-exam`](skills/chaoxing-exam/SKILL.md) | 课程考试卷 / 限时测验卷 | `exam/test/reVersionTestStartNew` | 逐题采集 + **按显示字母作答与校验** + JS 切题 + 人工确认交卷 | 120 题实测已跑通 |

> ⚠️ **不要跨 Skill 套用 DOM 假设**：特别是考试卷与作业页，在 **选项乱序映射**、**切题方式**、**单次渲染题数** 三处存在致命差异。

---

## 架构概览

```mermaid
flowchart TD
    Portal["门户 i.chaoxing.com/base<br/>(人工登录，不保存凭据)"] --> Course["课程页 mycourse/stu<br/>动态发现主内容 iframe 与 enc"]
    Course -->|"章节 → studentstudy"| Video["chaoxing-course<br/>视频播放 & 心跳监控"]
    Course -->|"作业标签 / 章节测验"| HW["chaoxing-homework<br/>doHomeWorkNew 答题"]
    Course -->|"考试说明页 examnotes"| Exam["chaoxing-exam<br/>reVersionTestStartNew 逐题考试"]

    Video -.->|"遇到风控/验证码"| HITL["人机配合 (Human-in-the-Loop)<br/>交由用户在可见浏览器处理"]
    HW -.->|"font-cxsecret / 图片题"| Vision["视觉兜底<br/>元素截图 → 多模态直读"]
    Exam -.->|"乱序映射 / 混淆 / 风控"| Vision
```

更详细的设计规范见 [`docs/architecture.md`](docs/architecture.md)。

---

## 目录结构

```text
chaoxing-skills/
├── README.md                          # 项目总览与快速上手
├── LICENSE                            # MIT 开源协议
├── .gitignore                         # 忽略本地浏览器配置、临时截图与缓存
├── docs/
│   ├── architecture.md                # 跨 Skill 设计规范与浏览器适配矩阵
│   └── pitfalls.md                    # 核心踩坑与事故复盘总汇
└── skills/
    ├── chaoxing-course/               # 📹 课程视频（挂课）
    │   ├── SKILL.md                   #   技能定义（流程 + 硬规则 + 触发词）
    │   └── CONTEXT.md                 #   交接文档（实测发现 + 待验证清单）
    ├── chaoxing-homework/             # 📝 作业与章节测验
    │   ├── SKILL.md
    │   └── CONTEXT.md
    └── chaoxing-exam/                 # 📋 考试卷
        ├── SKILL.md
        └── CONTEXT.md
```

---

## 快速安装

### 方式一：Clone 后按需复制

```bash
git clone https://github.com/Asasll91/chaoxing-skills.git
```

将需要的 Skill 目录整体复制到你的 Agent Skills 目录中即可：

```text
<agent-home>/skills/chaoxing-course/
<agent-home>/skills/chaoxing-homework/
<agent-home>/skills/chaoxing-exam/
```

### 方式二：使用 Skills CLI 安装（若你的 Agent 支持）

```bash
npx skills add Asasll91/chaoxing-skills
```

### 触发方式

每个 `SKILL.md` 的 Frontmatter 中均包含 `name`、`description` 和 `triggers`，支持自动匹配，也可以直接点名调用：

- **课程视频**：「帮我刷课」「挂课」「打开学习通看视频」
- **作业测验**：「用 `chaoxing-homework` 做章节测验」「超星作业」
- **考试卷**：「用 `chaoxing-exam` 采集考试题」「学习通考试」

---

## 运行前提与环境适配

1. **必须有可见浏览器**：登录、图形验证码、在线检测弹窗一律交由人工在界面中完成。
2. **必须支持执行页面 JS（`evaluate`）**：入口提取、切题、视频播放控制和写入校验均依赖页面 JS。
3. **无外部 OCR 依赖**：依赖当前多模态模型直接读截图，已移除早期的本地 OCR（如 Ollama + Qwen2.5-VL）依赖。

| 运行环境 | 浏览器驱动方式 |
|---|---|
| **ZCode** | 内置浏览器插件 In-App Browser（`agent.browsers.get("iab")`） |
| **DSH** | `playwright-core` 启动持久化可见 Chrome（`--remote-debugging-port=9333`）+ `connectOverCDP` |
| **OpenClaw** | 内置 browser 工具（历史版本兼容参考见各 `CONTEXT.md`） |
| **通用 Agent** | 等价映射：a11y snapshot、frame locator、evaluate、element screenshot |

---

## 三条最关键经验

> 完整事故复盘与 DOM 陷阱列表见 [`docs/pitfalls.md`](docs/pitfalls.md)。

1. **字体反复制（`font-cxsecret`）**  
   题干/选项容器带 `.font-cxsecret` 时，`innerText` 全是码点置换后的假字，但**页面渲染字形完全正确**。唯一可靠方案是 **元素截图 → 多模态读图**，不要尝试逆向解密字体映射。
2. **考试卷选项乱序（56 分事故复盘）**  
   考试页会出现 `<span data="C">B</span>`，显示字母与真实 `data` 值随机错位。**作答、写入与独立回读校验必须统一以显示字母为准**，否则会「错得一致、互相印证为正确」。
3. **视频假完成与多卡章节**  
   `duration` 尚未加载时容易误判已播完；应以 `ended === true` 或 `playingTime >= duration`（日志确认）为准，并遍历**所有**知识卡（`num=0,1,2...`）上的全部视频。

---

## 文档与待验证清单

- 📐 设计规范：[`docs/architecture.md`](docs/architecture.md)
- 💣 踩坑与事故复盘：[`docs/pitfalls.md`](docs/pitfalls.md)
- 📹 课程视频交接文档：[`skills/chaoxing-course/CONTEXT.md`](skills/chaoxing-course/CONTEXT.md)
- 📝 作业测验交接文档：[`skills/chaoxing-homework/CONTEXT.md`](skills/chaoxing-homework/CONTEXT.md)
- 📋 考试卷交接文档：[`skills/chaoxing-exam/CONTEXT.md`](skills/chaoxing-exam/CONTEXT.md)

当前主要待验证项（欢迎通过 Issue / PR 补充实测反馈）：

- [ ] **课程**：后台标签页播放持续性、倍速风控阈值、`freezePage2` / `monitor_temp` 实操交互、弹题插问（`.vjs-marker`）联动
- [ ] **作业**：分支 A 作业答题页与 `doHomeWorkNew` 同构性、实际提交流程与多次尝试限制、图片与字体混淆叠加场景
- [ ] **考试**：交卷弹窗与结果页完整交互、多选题评分规则、含 `font-cxsecret` 混淆的考试卷实测、图片/公式题截图路径

---

## 隐私与合规声明

- 本仓库**不包含**任何真实账号、密码、Cookie、Token、课程 ID、学校名称、个人截图或答题记录。
- 文档中所有示例参数（如 `<CID>`、`<CLID>`、`<CPI>`、`<ENC>`、`qid="…"`）均为占位符。
- 所有 Skill 均严守 **人机配合红线**：不保存凭据、不破解或绕过任何验证码 / 反爬 / 在线检测机制。
- 使用前请确保符合所在平台的使用条款与所在学校/机构的相关规定；本项目仅供学习与自动化工程研究参考。

---

## License

[MIT](LICENSE)
