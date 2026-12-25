**Algolia · 搜索相关性调优**

**Tune search relevance**　Keep the original ranks fixed and expose directional changes for all hits. A boost should reveal displaced products as well as the winner. 按原排名对齐每项变化，调权后同时看出提升项和被挤下去的结果。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　提高标题权重后，哪件商品受益，谁往后移了？这是否已经改变了线上排序？

<a name="example-algolia"></a>

**Same action · 同一步操作**　`Boost title` → `Moved up 2`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png" width="49%" align="top" alt="Algolia · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png" width="49%" align="top" alt="Algolia · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png" width="100%" align="top" alt="Algolia · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png" width="100%" align="top" alt="Algolia · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-algolia)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Search ranking lab**
>
> Test a ranking change against the current results.

**Base example · 基础示例**　`Boost title` → `Moved up 2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Query · “trail bag”
Use baseline
Product | Baseline | Preview
Day pack | 01 | 02
Soft case | 02 | 03
Trail bag | 03 | 01 · Moved up 2
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/algolia/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/algolia-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L1)

**Visual reference · 视觉参考**　Midnight bands separate query context from pale, tightly headed result sections.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色区固定查询，浅色双列对照排名，调权时保留原基线。

**Same action · 同一步操作**　`Boost title` → `Moved up 2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Trail bag · position
03
01
Show movement
Preview versus baseline
Query · “trail bag”
Use baseline
Product | Baseline | Preview
Day pack | 01 | 02
Soft case | 02 | 03
Trail bag | 03 | 01 · Moved up 2
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/algolia/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/algolia-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A merchandiser needs to know who loses visibility when a title boost promotes one product.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#algolia`

Reset before each trial. Keep the steps within a trial together. Open **Query settings** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Query settings**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　显示位次变化，调高标题权重，找出上升两位的结果，再恢复原排序。

`Show movement` → `Boost title` → `Use baseline`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Show movement` → `No rank changes`　·　Undo / 返回　`Hide movement`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide movement
Preview versus baseline
Query · “trail bag”
Boost title
Product | Baseline | Preview
Day pack | 01 | 01
Soft case | 02 | 02
Trail bag | 03 | 03
No rank changes
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Keep the query above both ranking columns while tuning weights. A new query resets the reference ranking before any rank movement is shown.

同一查询下调权，换查询先重设排名基线。

Pin a query above paired rankings. Mark moved results with their old and new ranks.

**Trade-off · 取舍**　Reordering a single list hides regressions outside the top result.

**Check in your project · 项目验收**　Change a weight twice and verify both comparisons use the same baseline query.

**Study prompt · 用户验证**　For store search freeze the query and inventory. Ask for both a winner and a displaced result to expose one-sided readings.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-algolia) · [CircleCI →](https://github.com/Billy775326/frontend-md/wiki/Example-circleci)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/algolia.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L341) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-algolia)
