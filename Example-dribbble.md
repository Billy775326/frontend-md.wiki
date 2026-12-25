**Dribbble · 设计作品初选**

**Shortlist design work**　Let the artist credit open from the work without losing the shortlist. Keep the saved count in view during the detour. 从作品署名进入作者视图，返回时保留搜索和收藏数量。

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　再收藏一件作品，看看作者的其他设计，回来后只撤销刚才那次收藏。

<a name="example-dribbble"></a>

**Same action · 同一步操作**　`Save Orbit` → `2 saved`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png" width="49%" align="top" alt="Dribbble · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png" width="49%" align="top" alt="Dribbble · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png" width="100%" align="top" alt="Dribbble · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png" width="100%" align="top" alt="Dribbble · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-dribbble)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Studio shortlist**
>
> Collect motion studies for a new studio identity.

**Base example · 基础示例**　`Save Orbit` → `2 saved`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Motion design
2 saved
Orbit
Remove Orbit
Sierra
Already saved
Afterglow
Arun · Identity
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/dribbble/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dribbble-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L36)

**Visual reference · 视觉参考**　A white gallery keeps art prominent. Pink directs attention to search and dark pills carry actions.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白底画廊保留收藏入口，查看作者后回到原作品与选择。

**Same action · 同一步操作**　`Save Orbit` → `2 saved`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Saved designs
2 / 2
including Orbit
Motion design
2 saved
Orbit
Remove Orbit
Sierra
Already saved
Afterglow
Arun · Identity
View Arun
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/dribbble/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dribbble-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L26)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A curator building a shortlist wants to check the author without losing a second saved design.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#dribbble`

Reset before each trial. Keep the steps within a trial together. Open **Collection brief** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Collection brief**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　收藏 Orbit，查看 Arun 的作品集，再返回并取消这次收藏。

`Save Orbit` → `View Arun` → `Back to results` → `Remove Orbit`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L19)

**Separate trial · 重置后另试**

**UX.md**　`View Arun` → `Arun · Identity portfolio`　·　Undo / 返回　`Back to results`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Back to results
1 saved
Afterglow
Arun · Identity portfolio
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Return to an item · 原位返回](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/return.md)　Keep save on the white shot tile when opening a creator profile. Switching collections should return to the shot only if it still belongs there.

按作品回到画廊，换收藏夹后先核对归属。

Put a save toggle beside each work and reveal creator details on inspection. Preserve gallery position.

**Trade-off · 取舍**　Persistent contact forms per tile shrink the work being judged.

**Check in your project · 项目验收**　Save two works with a keyboard, inspect one and return to its position with both marked.

**Study prompt · 用户验证**　Transfer to mood boards with persistent selection. Ask which items were saved before visiting the author.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Clay](https://github.com/Billy775326/frontend-md/wiki/Example-clay) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#user-content-example-dribbble) · [Figma →](https://github.com/Billy775326/frontend-md/wiki/Example-figma)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/dribbble.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L629) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-dribbble)
