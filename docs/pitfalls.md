# 核心踩坑与事故复盘总汇

本文档汇总了三个 Skill 在实测过程中踩过的关键问题，供开发与排查时速查。

---

## 1. 考试卷：选项显示字母 ≠ 真实 `data` 值（高危 · 56 分事故）

- **所属模块**：`chaoxing-exam`
- **现象**：140 题考试全部填满、两轮内部校验「通过」，但最终仅得 56 分。
- **根因**：考试页的选项 `data` 属性是**随机乱序**的：
  ```html
  <!-- 页面显示 B，但真实 data 值是 C -->
  <span data="C" qid="…" class="... num_option fl">B</span>
  ```
  旧脚本按 `data` 值去匹配模型给出的「显示字母」，导致单选 60 题错位 45 题、多选 30 题错位 15 题。
- **为何校验没拦住**：写入和回读使用了同一套错误的 `data` 逻辑，**错得一致 ⇒ 互相印证为「正确」**。
- **修复方案**：
  - 作答、写入统一以 **显示字母（`span.innerText.trim()`）** 为准；
  - 独立回读校验也必须读取页面上带 `check_answer` 的**显示字母集合**，不能只看 `#answer<qid>`；
  - 交卷前抽样人工核对 3–5 题的屏幕选中文字。

---

## 2. 考试卷：判断题 `value` 被 `.split("")` 拆碎

- **所属模块**：`chaoxing-exam`
- **现象**：40 道判断题全部未写入。
- **根因**：判断题的值是整串 `"true"` / `"false"`，不能像多选题字母串那样做 `.split("")`。
- **修复方案**：判断题按完整字符串单独处理。

---

## 3. 考试卷：多选题 DOM 结构差异与拼接顺序

- **所属模块**：`chaoxing-exam`
- **差异点**：
  - 选项序号容器 class 为 `.num_option_dx`（而非 `.num_option`）；
  - 没有 `.answer_p`，选项文本在同级 `div` 中。
- **拼接顺序**：平台按**点击顺序**拼接多选答案（如实测显示序 ABE 拼出 `ADC`），回读校验必须按**集合相等**比较，而非字符串相等。

---

## 4. 考试卷：切题必须调用 JS 函数

- **所属模块**：`chaoxing-exam`
- **现象**：用 `page.click(".nextDiv a")` 触发整页重载，未保存且卡在第 1 题。
- **修复方案**：在页面 `evaluate` 中调用 `window.getTheNextQuestion(1)`（会先提交当前题再跳下一题）。

---

## 5. 作业与测验：`font-cxsecret` 字体反复制

- **所属模块**：`chaoxing-homework` / `chaoxing-exam`（可能出现）
- **现象**：DOM `innerText` 读出假字（码点被 base64 `@font-face font-cxsecret` 置换），但人眼看到的渲染字形完全正确。
- **快速检测**：
  ```js
  [...document.styleSheets].some(ss => {
    try {
      return [...ss.cssRules].some(r => r.type === 5 && /cxsecret/i.test(r.cssText));
    } catch { return false; }
  });
  ```
- **修复方案**：**元素/视口截图 → 多模态模型读图**。不要逆向解密字体映射（脆弱且不必要）。

---

## 6. 作业与测验：图片防盗链与无 CORS

- **所属模块**：`chaoxing-homework`
- **现象**：`p.ananas.chaoxing.com` 图片直接 `fetch` 返回 `403`，`canvas.toDataURL()` 报 tainted canvas，页面内 `fetch` 被 CORS 拦截。
- **修复方案**：只允许对浏览器已渲染的像素做 **元素截图**（自带会话 Cookie），然后交给多模态模型读图。

---

## 7. 课程视频：假完成与多卡章节

- **所属模块**：`chaoxing-course`
- **现象**：
  - `duration` 尚未加载完时，脚本可能误判视频已播完；
  - 章节学习页默认只加载 `num=0` 的知识卡（常常是 PDF 文档），真正的视频在 `num=1, 2...` 卡中，且一节可能有 2–3 个视频。
- **修复方案**：
  - 判定完成必须基于 `ended === true` 或 `playingTime >= duration`（配合 `/mooc-ans/multimedia/log/` 上报校验）；
  - 遍历当前章节的全部知识卡（修改 `#iframe` 的 `num` 参数）。

---

## 8. 通用入口陷阱

| 陷阱 | 说明与规避 |
|---|---|
| 顶部「任务」标签 | 是课堂活动（签到/选人），**不是**章节任务点或作业 |
| 主内容 iframe ID 不固定 | 实测存在 `frame_content-zj`、`frame_content-hd` 等，必须按 `src` 正则动态发现 |
| 顶层 locator 不穿透 iframe | 必须显式使用 `frameLocator` 逐层进入 |
| 考试页分题型重复编号 | 部分试卷各题型独立从 1 编号（如 60/30/30/20），跳转时须按分区索引定位 |
| `launchPersistentContext` 冲突 | 不要同时再传 `--user-data-dir`，会直接报错 |
| 整页跳转中途读取 | 若 `document.readyState === "interactive"` 或计时器空白，等待 3–4s 重读即可 |
