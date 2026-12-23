[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# WIRED · 长篇专题阅读

**Read a long feature**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wired-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/wired/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L248)

[![WIRED · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#wired`

Choose a version and reset before each action. Open **Reporting notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Reporting notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use a readable body column with section anchors. Place extended captions beside figures with a route back into the argument.

黑白杂志标题配章节锚点，放大插图后回到引用段落。

**Trade-off · 取舍**　Repeated full-width promotion panels interrupt continuity.

**Check in your project · 项目验收**　Open a figure from the middle of an article, dismiss it and resume at the referenced paragraph.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/wired.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L981) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Vodafone](https://github.com/Billy775326/frontend-md/wiki/Example-vodafone) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)
