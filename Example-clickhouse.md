**ClickHouse · 查询性能排查**

**Inspect query performance**　Compare the largest scan with the longest duration by query ID. A pinned query must remain the reference when the sort changes. 固定 q71，排序变化时按 ID 比较扫描量与耗时，避免把新首行当成原查询。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　最大扫描量对应的查询也最慢吗？改变排序后说明详情所属的查询。

<a name="example-clickhouse"></a>

**Same action · 同一步操作**　`Sort by rows` → `Largest scan first`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png" width="49%" align="top" alt="ClickHouse · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png" width="49%" align="top" alt="ClickHouse · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png" width="100%" align="top" alt="ClickHouse · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png" width="100%" align="top" alt="ClickHouse · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-clickhouse)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Query activity**
>
> Find expensive reads and compare them with slow requests.

**Base example · 基础示例**　`Sort by rows` → `Largest scan first`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sort by time
Largest scan first
Query ID | Time | Rows
q93 | 0.4 s | 98 M
q71 | 2.1 s | 31 M
Selected q71 · 2.1 s · 31 M rows
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/clickhouse/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clickhouse-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L27)

**Visual reference · 视觉参考**　Bright yellow statistics command attention on near-black surfaces.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　亮黄突出当前指标，按扫描量排序后仍用查询标识关联详情。

**Same action · 同一步操作**　`Sort by rows` → `Largest scan first`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
q71
31 M rows
q93
98 M rows
Sort by time
Largest scan first
Query ID | Time | Rows
q93 | 0.4 s | 98 M
q71 | 2.1 s | 31 M
Selected q71 · 2.1 s · 31 M rows
Compare with q93
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/clickhouse/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clickhouse-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L32)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A query analyst needs to separate elapsed time from scan volume without switching the query under inspection.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#clickhouse`

Reset before each trial. Keep the steps within a trial together. Open **Query window** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Query window**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　按扫描量重排，对比 q93 与 q71，再按耗时还原，核对选中项。

`Sort by rows` → `Compare with q93` → `Sort by time`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L19)

**Separate trial · 重置后另试**

**UX.md**　`Compare with q93` → `67 M more rows`　·　Undo / 返回　`Close query comparison`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sort by rows
Longest first
Query ID | Time | Rows
q71 | 2.1 s | 31 M
q93 | 0.4 s | 98 M
Selected q71 · 2.1 s · 31 M rows
Close query comparison
q93 · 67 M more rows
q71 · 2.1 s
31 M
q93 · 0.4 s
98 M
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Selection and detail · 选中与详情](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/inspector.md)　Anchor details to the query ID in the yellow metric view. Aggregate rows need a drill-down to a single execution before exposing its text.

按查询标识打开明细，汇总行先选单次执行。

Highlight one selected metric. Align execution time, scanned rows and query ID for comparison.

**Trade-off · 取舍**　Turning every metric yellow gives outliers no visual priority.

**Check in your project · 项目验收**　Sort by scanned rows and open the longest query. Verify its identifier still matches.

**Study prompt · 用户验证**　For slow requests keep duration separate from payload size. Ask which query remained selected after the largest scan moved up.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← CircleCI](https://github.com/Billy775326/frontend-md/wiki/Example-circleci) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-clickhouse) · [Composio →](https://github.com/Billy775326/frontend-md/wiki/Example-composio)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/clickhouse.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L357) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-clickhouse)
