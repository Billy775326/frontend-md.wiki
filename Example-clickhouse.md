[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# ClickHouse · 查询性能排查

**Inspect query performance**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/clickhouse/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L357) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L27)

## DESIGN.md

**Visual reference · 视觉参考**　Bright yellow statistics command attention on near-black surfaces.

The main task comes first. **Query window** follows below. 主任务在上，相关资料在页面下方。

[![ClickHouse · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Query window nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Query window。无匹配时可清除条件，恢复原列表。

[![ClickHouse · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#clickhouse`

`Sort by rows` → `Largest scan first`

Open **Query window** and press Esc to return. In the UX version, inspect **Source** alongside your work. Try **Focus** to hide the panel.

打开 **Query window**，按 Esc 返回。切到第二版，可在工作区旁核对 **Source**，再点 **Focus** 收起资料区。

## Review · 设计评审

Highlight one selected metric. Align execution time, scanned rows and query ID for comparison.

亮黄突出当前指标，按扫描量排序后仍用查询标识关联详情。

**Trade-off · 取舍**　Turning every metric yellow gives outliers no visual priority.

**Check in your project · 项目验收**　Sort by scanned rows and open the longest query. Verify its identifier still matches.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/clickhouse.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← CircleCI](https://github.com/Billy775326/frontend-md/wiki/Example-circleci) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Composio →](https://github.com/Billy775326/frontend-md/wiki/Example-composio)
