[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# ClickHouse · 查询性能排查

**Inspect query performance**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clickhouse-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/clickhouse/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L27)

[![ClickHouse · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png)

**Visual reference · 视觉参考**　Bright yellow statistics command attention on near-black surfaces.

## DESIGN.md + UX.md

Compare the largest scan with the longest duration by query ID. A pinned query must remain the reference when the sort changes. 固定 q71，排序变化时按 ID 比较扫描量与耗时，避免把新首行当成原查询。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clickhouse-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/clickhouse/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L32)

[![ClickHouse · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#clickhouse`

Choose a version and reset before each action. Open **Query window** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Query window**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Highlight one selected metric. Align execution time, scanned rows and query ID for comparison.

亮黄突出当前指标，按扫描量排序后仍用查询标识关联详情。

**Trade-off · 取舍**　Turning every metric yellow gives outliers no visual priority.

**Check in your project · 项目验收**　Sort by scanned rows and open the longest query. Verify its identifier still matches.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/clickhouse.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L357) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← CircleCI](https://github.com/Billy775326/frontend-md/wiki/Example-circleci) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Composio →](https://github.com/Billy775326/frontend-md/wiki/Example-composio)
