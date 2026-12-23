[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# WIRED · 长篇专题阅读

**Read a long feature**

**给参与者的任务**　作者说北部线路增长最快。用原始数值验证，再接着读引用该图的段落。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A reader checking a magazine claim needs to return to the paragraph after consulting raw values.

**体验目标**　黑白杂志标题配章节锚点，放大插图后回到引用段落。

Both images show the result of **Open exhibit 3**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Inside the night train**
>
> An overnight journey on the northern corridor reveals a growing network of sleeper routes.

**Base example · 基础示例**　`Open exhibit 3` → `Exhibit 3 · Source values`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
FEATURE / SECTION 03
Night services grew fastest on the northern corridor.
Return to paragraph
Exhibit 3 · Source values
Route | 2024 | 2025
North | 18 | 31
West | 22 | 26
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wired-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/wired/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L199)

[![WIRED · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design.png)

**Visual reference · 视觉参考**　A stark black masthead and narrow display type create a magazine hierarchy on white.

## DESIGN.md + UX.md

Bring the weekly increase into the paragraph. Keep the exhibit reachable for readers who want to verify the subtraction for each corridor. 在原段落核对每周班次增量，展开图表后可对照两条线路的原始年份数据。

**Same action · 同一步操作**　`Open exhibit 3` → `Exhibit 3 · Source values`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Feature
Section 03
Exhibit 3
FEATURE / SECTION 03
Night services grew fastest on the northern corridor.
Return to paragraph
Exhibit 3 · Source values
Route | 2024 | 2025
North | 18 | 31
West | 22 | 26
Compare growth
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wired-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/wired/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L248)

[![WIRED · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#wired`

Reset before each trial. Keep the steps within a trial together. Open **Reporting notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Reporting notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　打开图三，核对北区增长，再回到引文段落。

`Open exhibit 3` → `Compare growth` → `Hide growth` → `Return to paragraph`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L149)

**Separate trial · 重置后另试**

**UX.md**　`Compare growth` → `North +13`　·　Undo / 返回　`Hide growth`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
FEATURE / SECTION 03
Night services grew fastest on the northern corridor.
Open exhibit 3
Exhibit 3 · Weekly services · 2024–25
Hide growth
North +13 · West +4 weekly services
~~~

</details>

## Review · 设计评审

Use a readable body column with section anchors. Place extended captions beside figures with a route back into the argument.

**Trade-off · 取舍**　Repeated full-width promotion panels interrupt continuity.

**Check in your project · 项目验收**　Open a figure from the middle of an article, dismiss it and resume at the referenced paragraph.

**Study prompt · 用户验证**　For a data story keep source units next to the prose. Ask the reader to justify the headline with a value from the exhibit.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/wired.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L981) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Vodafone](https://github.com/Billy775326/frontend-md/wiki/Example-vodafone) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)
