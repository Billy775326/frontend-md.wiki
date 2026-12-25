**Databricks · 数据血缘追溯**

**Trace a dataset upstream**　Turn the lineage path into a versioned job trace. Preserve the original dataset revision as earlier ancestors come into view. 沿血缘逐层查任务，固定目标数据版本，返回上一层时收起更早的链路。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　从清洗好的订单表追溯到原始记录。哪次作业连接两个版本，回来时在哪个版本？

<a name="example-databricks"></a>

**Same action · 同一步操作**　`Trace upstream` → `orders_raw`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png" width="49%" align="top" alt="Databricks · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png" width="49%" align="top" alt="Databricks · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png" width="100%" align="top" alt="Databricks · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png" width="100%" align="top" alt="Databricks · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-databricks)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Dataset lineage**
>
> Trace the source of the daily sales report.

**Base example · 基础示例**　`Trace upstream` → `orders_raw`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
sales_daily · v8
←
clean_orders · v4
← orders_raw
orders_raw · v2
Ingest job 12
Back to clean_orders · v4
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/databricks/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/databricks-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L62)

**Visual reference · 视觉参考**　Warm stone sections alternate with navy teal. Mono labels distinguish technical names.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖灰分区固定数据集，等宽路径逐层追溯，返回时保留版本。

**Same action · 同一步操作**　`Trace upstream` → `orders_raw`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
orders_raw · v2
Job 12
clean_orders · v4
Show job path
sales_daily · v8
←
clean_orders · v4
← orders_raw
orders_raw · v2
Ingest job 12
Back to clean_orders · v4
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/databricks/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/databricks-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L67)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A steward investigating a sales discrepancy needs the exact raw ancestor of a cleaned table.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#databricks`

Reset before each trial. Keep the steps within a trial together. Open **Data catalogue** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Data catalogue**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　追到原始订单，查看两段作业，再回到清洗表第四版核对路径。

`Trace upstream` → `Show job path` → `Back to clean_orders · v4`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L36)

**Separate trial · 重置后另试**

**UX.md**　`Show job path` → `28 → sales_daily`　·　Undo / 返回　`Hide job path`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide job path
clean_orders@v4 → 28 → sales_daily@v8
sales_daily · v8
←
clean_orders · v4
clean_orders · v4
Transform job 28
Trace upstream
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Make each monospace path segment a return point within the pinned dataset revision. Crossing into a different catalog requires a new permission check.

路径逐层返回固定版本，跨目录重新校验权限。

Keep the selected dataset in a fixed header and let people step through upstream jobs with a path back.

**Trade-off · 取舍**　An expanded graph of all branches overwhelms a single investigation.

**Check in your project · 项目验收**　Follow two ancestors, then step back to the same version of the intermediate dataset.

**Study prompt · 用户验证**　In report lineage pair each source with a revision. Record whether a user attributes a transformation to the adjacent job.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Composio](https://github.com/Billy775326/frontend-md/wiki/Example-composio) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-databricks) · [Docker →](https://github.com/Billy775326/frontend-md/wiki/Example-docker)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/databricks.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L373) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-databricks)
