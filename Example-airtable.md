[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Airtable · 记录视图切换

**Switch record views**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Editorial calendar**
>
> Review the publication queue as a table or a visual collection.

**Base example · 基础示例**　`Gallery` → `Gallery view`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Grid
Gallery
Gallery view · Record 31 selected
Orbit
#31 · In review
Valley
#32 · Draft
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airtable-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/airtable/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L1)

[![Airtable · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png)

**Visual reference · 视觉参考**　White editorial space supports dense content while bold colored cards distinguish groups.

## DESIGN.md + UX.md

Edit the stage on record 31 itself. Both the row and the illustrated card must show that edit, even after switching views. 直接改第 31 条的阶段，表格与画廊共享同一记录，切换后能撤回。

**UX.md**　`Approve Orbit` → `Approved`　·　Undo / 返回　`Undo approval`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
#31 · Orbit
Undo approval
Grid
Gallery
Story | Stage | Owner
#31 · Orbit | Approved | Casey
#32 · Valley | Draft | Jo
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airtable-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/airtable/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L1)

[![Airtable · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#airtable`

Choose a version and reset before each action. Open **Publication notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Publication notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use colored view selectors above a quiet grid. Keep one selected record when switching to a gallery.

色块区分视图，表格和画廊共享记录，切换后保留修改与选中项。

**Trade-off · 取舍**　Separate record copies for each view make edits look inconsistent.

**Check in your project · 项目验收**　Edit a title in the gallery and open the grid. Verify the same identity and updated title.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/airtable.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L613) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [Clay →](https://github.com/Billy775326/frontend-md/wiki/Example-clay)
