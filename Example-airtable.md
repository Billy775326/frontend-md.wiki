**Airtable · 记录视图切换**

**Switch record views**　Edit the stage on record 31 itself. Both the row and the illustrated card must show that edit, even after switching views. 直接改第 31 条的阶段，表格与画廊共享同一记录，切换后能撤回。

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　在表格里批准 Orbit，再换一种视图撤回。另一个作品的状态有没有一起变化？

<a name="example-airtable"></a>

**Same action · 同一步操作**　`Gallery` → `Gallery view`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png" width="49%" align="top" alt="Airtable · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png" width="49%" align="top" alt="Airtable · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png" width="100%" align="top" alt="Airtable · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png" width="100%" align="top" alt="Airtable · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-airtable)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/airtable/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airtable-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L1)

**Visual reference · 视觉参考**　White editorial space supports dense content while bold colored cards distinguish groups.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　色块区分视图，表格和画廊共享记录，切换后保留修改与选中项。

**Same action · 同一步操作**　`Gallery` → `Gallery view`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Selection
Orbit #31
View
Gallery
Record count
2
#31 · Orbit
Approve Orbit
Grid
Gallery
Gallery view · Record 31 selected
Orbit
#31 · In review
Valley
#32 · Draft
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/airtable/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airtable-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An editor moves between a grid and gallery while approving a single asset.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#airtable`

Reset before each trial. Keep the steps within a trial together. Open **Publication notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Publication notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　批准 Orbit，切为画廊，撤回批准，再回表格核对记录编号。

`Approve Orbit` → `Gallery` → `Undo approval` → `Grid`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L1)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Switching views · 同级视图切换](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/tabs.md)　Let the colored view switcher change presentation around the same record. If a gallery filter excludes an edited row, explain where to find it in the grid.

按记录切视图。被画廊过滤的行可回表格定位。

Use colored view selectors above a quiet grid. Keep one selected record when switching to a gallery.

**Trade-off · 取舍**　Separate record copies for each view make edits look inconsistent.

**Check in your project · 项目验收**　Edit a title in the gallery and open the grid. Verify the same identity and updated title.

**Study prompt · 用户验证**　In an asset library use an immutable ID across views. Check whether Valley ever inherits the approval.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#user-content-example-airtable) · [Clay →](https://github.com/Billy775326/frontend-md/wiki/Example-clay)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/airtable.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L613) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-airtable)
