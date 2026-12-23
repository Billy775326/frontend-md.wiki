[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# ClickHouse · 查询性能排查

**Inspect query performance**

亮黄突出当前指标，按扫描量排序后仍用查询标识关联详情。

## 1. Before · 模拟反例

Metric values lose their keys · 数值与查询标识分离

![ClickHouse · Metric values lose their keys](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-before.png)

## 2. Layout · 界面设计

Bright yellow statistics command attention on near-black surfaces.

Highlight one selected metric. Align execution time, scanned rows and query ID for comparison.

![ClickHouse · Sort by rows](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Sort by rows` → `Largest scan first`

![ClickHouse · Largest scan first](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Turning every metric yellow gives outliers no visual priority.

**Check in your project · 项目验收**　Sort by scanned rows and open the longest query. Verify its identifier still matches.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/clickhouse.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
