[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Databricks · 数据血缘追溯

**Trace a dataset upstream**

**给参与者的任务**　从清洗好的订单表追溯到原始记录。哪次作业连接两个版本，回来时在哪个版本？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A steward investigating a sales discrepancy needs the exact raw ancestor of a cleaned table.

**体验目标**　暖灰分区固定数据集，等宽路径逐层追溯，返回时保留版本。

Both images show the result of **Trace upstream**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/databricks-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/databricks/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L62)

[![Databricks · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png)

**Visual reference · 视觉参考**　Warm stone sections alternate with navy teal. Mono labels distinguish technical names.

## DESIGN.md + UX.md

Turn the lineage path into a versioned job trace. Preserve the original dataset revision as earlier ancestors come into view. 沿血缘逐层查任务，固定目标数据版本，返回上一层时收起更早的链路。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/databricks-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/databricks/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L67)

[![Databricks · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#databricks`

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

## Review · 设计评审

Keep the selected dataset in a fixed header and let people step through upstream jobs with a path back.

**Trade-off · 取舍**　An expanded graph of all branches overwhelms a single investigation.

**Check in your project · 项目验收**　Follow two ancestors, then step back to the same version of the intermediate dataset.

**Study prompt · 用户验证**　In report lineage pair each source with a revision. Record whether a user attributes a transformation to the adjacent job.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/databricks.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L373) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Composio](https://github.com/Billy775326/frontend-md/wiki/Example-composio) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Docker →](https://github.com/Billy775326/frontend-md/wiki/Example-docker)
