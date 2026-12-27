---
name: chaoxing-course
description: "Automate 超星学习通 (i.chaoxing.com) course-video watching (挂课/刷课) in ZCode's in-app browser: pull direct chapter/video entries from page DOM, drive the video.js player, verify progress via the multimedia log, and handle online-check popups / captchas with human-in-the-loop. Use when: user asks to 刷课/挂课/看视频/刷视频课 on chaoxing/超星/学习通."
triggers:
  - 帮我刷课
  - 挂课
  - 刷视频课
  - 超星课程
  - 学习通视频
  - 看视频
  - 打开学习通
  - 打开超星
  - chaoxing course
---

# 超星学习通 · 课程视频（挂课）

## 概述

在 ZCode 内置浏览器（In-App Browser）中自动完成课程视频任务点：

1. 登录（人工）→ 2. 从页面 DOM 拉取课程/章节**直连入口** → 3. 驱动 video.js 播放 → 4. 监控进度与「在线检测」弹窗 → 5. 异常时人机配合恢复

核心设计：**入口直连**（URL 参数从页面 DOM/脚本拉取后直接 `goto`，尽量少图形点击）；**人机配合**（登录、验证码、风控弹窗由人工完成）。

## 浏览器选择（按 agent 环境适配）

本 skill 的**流程逻辑与浏览器工具解耦**：根据当前 agent 的浏览器能力选择对应工具，下文命令以 ZCode 为默认写法，其他环境按等价能力映射。

| 运行环境 | 浏览器工具 |
|----------|-----------|
| **ZCode**（本 skill 默认） | browser-use 插件 In-App Browser：`agent.browsers.get("iab")`，经 `mcp__node_repl__js` 驱动（API 见下） |
| **DSH** | 无内置浏览器 → `playwright-core` 起可见 Chrome（`--remote-debugging-port=9333`），之后每次 `connectOverCDP`。完整写法见 `chaoxing-exam/SKILL.md`「DSH 适配层」 |
| **OpenClaw** | 内置 browser 工具（`browser open / act kind=…` 语法，迁移对照见 CONTEXT.md） |
| **其他 agent** | 等价映射：DOM 快照→accessibility snapshot、frame 内定位→frame locator、页面 JS→evaluate、元素截图→screenshot |

**工具选择原则（硬要求）：**
1. MUST be visible to the user — 登录、验证码、在线检测弹窗都需要人在浏览器面板上亲手操作（人机配合是本 skill 的硬依赖）
2. MUST support: iframe 穿透读取/定位、页面 JS 执行、元素或页面截图
3. 同一环境内不要中途更换浏览器工具；会话间 cookie 不共享，换工具意味着重新登录

## 运行环境

- **浏览器**：ZCode In-App Browser（`agent.browsers.get("iab")`），通过 `mcp__node_repl__js` 驱动
- **面板可见性**：浏览器面板必须保持打开且停留在本标签页（用户随时可能点击导航，每次操作前先核对 tab 状态）
- 当前对话模型自带多模态能力（读截图），无需任何外部 OCR/服务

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
2. **验证码 / 在线检测 / 风控弹窗**：检测到即通知用户在侧边栏完成，agent 轮询等待恢复信号后继续。
   - **NEVER attempt to read, solve, bypass, or automate any captcha or risk-control challenge.**
3. 等待期间不要刷新页面打断用户操作。

Cookie 有效期较长，重复使用通常已登录（快照标题为「个人空间」即已登录）。

## 入口拉取策略（ENTRY PULL）

> 以下 URL/参数格式均为 2026-09-24 实测。

### L1 门户 → 课程

`i.chaoxing.com/base` 的课程列表在 iframe 中，快照可直接读到每门课的链接：

```
https://mooc1.chaoxing.com/visit/stucoursemiddle?courseid=<CID>&clazzid=<CLID>&cpi=<CPI>&ismooc2=1&v=2
```

从快照提取 courseid/clazzid/cpi 即可，**无需点击课程卡片**。

### L2 课程页 → 章节列表

`goto` 上面的 URL 自动 302 到 `mooc2-ans.chaoxing.com/mooc2-ans/mycourse/stu?…&enc=…`。
顶部导航（`javascript:void(0)` JS 切签）：AI助教(或AI工作台)/任务/章节/讨论/作业/考试/…

- ⚠️ **「任务」标签不是章节任务点**——它是课堂活动列表（签到/选人，`mobilelearn.chaoxing.com/.../stuActiveList`），挂课不用它
- 点 `getByRole("link", { name: "章节", exact: true })` 打开章节列表
- **主内容 iframe 的 id 按课程模板变化**（实测 `frame_content-zj`、`frame_content-hd`）——**动态发现，禁止写死**：
  ```js
  // 顶层 evaluate：按 src 关键字找当前主内容 iframe
  Array.from(document.querySelectorAll("iframe")).find(f => /studentcourse/.test(f.src))?.id
  ```

### L3 直连章节学习页（核心技巧）

章节列表 iframe 的内联脚本带全部参数：

```js
// frameLocator("#<发现的frameId>").locator("body").evaluate：
const all = [...document.querySelectorAll("script:not([src])")].map(s => s.textContent).join("\n");
const enc = all.match(/var\s+enc\s*=\s*"([^"]+)"/)[1];
const cpi = all.match(/var\s+cpi\s*=\s*(\d+)/)[1];
// 章节条目：.chapter_item（或 .posCatalog_select），id="cur<knowledgeId>"
const chapterIds = [...document.querySelectorAll(".chapter_item")].map(el => el.id.replace(/^cur/, ""));
```

直连章节学习页（courseid/clazzid 取自当前 URL）：

```
https://mooc1.chaoxing.com/mycourse/studentstudy?chapterId=<knowledgeId>&courseId=<CID>&clazzid=<CLID>&cpi=<CPI>&enc=<ENC>&mooc2=1&hidetype=0&fanyaVersion=0
```

每门课的 enc **各自独立**，不能跨课复用。

### L4 学习页结构与章节树

「学生学习页面」(studentstudy) 内含：

| 元素 | 说明 |
|------|------|
| `#iframe` | 知识卡主内容：`mooc-ans/knowledge/cards?clazzid=&courseid=&knowledgeid=&num=<N>&ut=s&cpi=…`；`num` 切卡（0,1,2…） |
| `#reportFrame` / `#popFrameId` / `#hidePopFrameId` / `#voteIframe` | 上报/弹窗通道 frame |
| `#detectUrl`（隐藏域） | 在线检测脚本 URL |
| `#passSimulateValue`（隐藏域） | `"false"`=检测开启 |
| `#freezePage2` | 预置冻结遮罩（见弹窗处理） |

**章节树**（左侧目录）：`.posCatalog_select#cur<knowledgeId>` + `.posCatalog_name` 标题，一次可拉全课程 id↔标题；节点内 `.jobUnfinishCount` = 未完成任务数。

知识卡内附件类型：

- **视频**：`iframe.ans-insertvideo-online`，属性 `objectid`、`mid`、`data`（JSON：name/fastforward/switchwindow/v_begin/v_end）
- PDF 文档（阅读型任务点）：`iframe.insertdoc-online-pdf`
- 章节测验：iframe class 为空、`src` 含 `ananas/modules/work`——**属于 chaoxing-homework skill 的范围，挂课跳过**

**fresh load 默认 num=0 卡（可能是 PDF）**，视频常在更高 num 卡：改 `#iframe` src 的 `num` 参数切卡，切后等 3–5 秒再定位：

```js
await tab.playwright.evaluate(() => {
  const f = document.querySelector("#iframe");
  const u = new URL(f.src);
  u.searchParams.set("num", "1");
  f.src = u.toString();
});
```

## 播放流程

### 定位视频

```js
const inner = tab.playwright.frameLocator("#iframe")
  .frameLocator('iframe[objectid="<OBJECTID>"]');
```

多个视频/多张卡逐个处理。

### 开始播放

播放大按钮 `.vjs-big-play-button` 会被覆盖拿不到点击坐标，**用 API 播放**（静音不影响进度记录）：

```js
await inner.locator("body").evaluate(async () => {
  const v = document.querySelector("video");
  v.muted = true;
  for (let i = 0; i < 3; i++) {   // 刚加载时可能 AbortError，重试即可
    try { await v.play(); return; }
    catch (e) { if (i === 2) throw e; await new Promise(r => setTimeout(r, 1200)); }
  }
});
```

播放器为 video.js 7：`<video id="video_html5_api" class="vjs-tech">`，实例 `videojs.getPlayer("video")`，视频源为带签名 MP4。进度条上的 `.vjs-marker` 是弹题插问点（有 marker 的视频中途会弹题）。

### 进度上报与完成判定

播放器周期性（约每分钟）GET：

```
/mooc-ans/multimedia/log/a/<personid>/<enc>?clazzId=<CLID>&playingTime=<T>&duration=<D>&clipTime=…
```

验证方法：`performance.getEntriesByType("resource")` 过滤 `multimedia/log`。**完成判定：`playingTime` ≥ `duration`**（或自然播完 `paused=true` 且 `currentTime≈duration`）。

### 续播与中断

- 重新打开页面视频**从头开始**（不自动 seek 原位置）；已看时段由 log 的 clipTime 记账，不丢
- 页面被导航离开（用户点击/跳转）= 播放停止；agent 每批操作前先 `tabs.list()` 核对该 tab URL 还在 studentstudy，被导航走就重新直连打开
- 用户随时会手动操作侧边栏（暂停/点击），**动手前先读当前状态，不要抢控制权**

## 「是否在线」弹窗（监控与恢复）

页面每 30 秒心跳 `detect.chaoxing.com/api/monitor`（`#detectUrl` 指向的 `passport2-onlineinfo.js` 驱动）。服务端判定异常（`status=false`）时三选一：

| 形态 | 表现 | 恢复方式 |
|------|------|----------|
| 监控跳转 | 整页重定向 `detect.chaoxing.com/api/monitor_temp?…` 验证页 | **人工**过验证后跳回 |
| 冻结遮罩 | `#freezePage2` 显示（`isShow="true"`，文案在 `#freezePageInfo`），暂停全部视频；随后 kaptcha 图形验证码（人工填码 → `/kaptcha-img/ajaxValidate2` → 新 `enc` → `reloadAndSetNewJs` 重新挂监控） | **人工**填验证码 |
| 反爬全屏层 | `safefilter` 全屏 iframe `antispiderShowVerify.ac?app=1` | **人工**完成验证 |

另有「本次学习时长已达上限，请休息」弹窗（每日学习时长上限）——告知用户，等待或结束本次挂课。

### 监控循环

每 30–60 秒一次检查（一个 evaluate）：

1. `video.paused` 是否异常、`currentTime` 是否推进
2. 顶层 `#freezePage2` 的 `isShow`/可见性、是否出现 safefilter iframe
3. `tab.url()` 是否仍是 studentstudy

异常 → **通知用户人工完成验证** → 轮询恢复信号（视频恢复播放/遮罩消失）→ 继续。不要刷新页面，不要替用户填验证码。

### 视觉兜底（反爬/异常必读）

监控里**一旦出现下列任一信号，立刻截图 → 读图确认实际界面状态**，不要只靠 DOM 判断：

1. **反爬/风控**：`safefilter` 全屏 iframe、`detect.chaoxing.com` 跳转、冻结遮罩 `#freezePage2`、图形验证码弹层
2. **状态与画面不一致**：DOM 看起来正常但进度不动、遮罩 `isShow` 为假却明显挡住了页面
3. **语序明显错误**：页面文本读出来语义错乱/不可读（可能是字体混淆或渲染异常）

> 截图只用于**看清状态**并告知用户该点什么。
> **NEVER** 用视觉去读/破解验证码，也 NEVER 替用户完成在线检测——那部分永远交给人。

**HARD RULES:**
- NEVER seek/drag the progress bar unless `enableFastForward=1` in the video's `data` config; server may not credit skipped time.
- Playback rate stays 1x–1.25x. Higher multipliers are NOT verified against time-credit logic and risk-control.
- The in-app browser pane MUST stay open, visible, and on this tab while watching.
- NEVER automate/bypass captcha or the online-check.

## 错误处理

| 情况 | 处理 |
|------|------|
| 未登录（跳 passport2） | 打开页面让用户手动登录，等待确认 |
| play() AbortError | 间隔 1.2s 重试（最多 3 次） |
| 在线检测/验证码/风控弹窗 | 通知用户人工完成，轮询等待恢复 |
| 视频暂停且无弹窗 | 读状态后重新 play；连续异常再报用户 |
| tab 被导航走 | tabs.list() 核对后重新直连打开章节页 |
| 截图超时 | 等待数秒重试一次；仍失败先做非视觉步骤 |

## 待验证清单

- [ ] 后台标签下视频是否持续播放（本 tab 在前台但窗口失焦时未观察到暂停）
- [ ] 有 `.vjs-marker` 弹题视频的实测与应对（弹题属于答题范畴，可转 chaoxing-homework 处理）
- [ ] 倍速播放对时长记录/风控的影响
- [ ] freezePage2 + kaptcha 弹窗实操截图（依赖服务端触发）
- [ ] monitor_temp 验证页完整交互
- [ ] 多视频/多卡章节自动续播稳定性
