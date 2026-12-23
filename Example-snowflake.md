[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Snowflake · 计算用量核对

**Inspect compute usage**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/snowflake/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L469) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L208)

## DESIGN.md

**Visual reference · 视觉参考**　Sky-blue actions on white and cool gray bands keep section boundaries clear.

The main task comes first. **Metering** follows below. 主任务在上，相关资料在页面下方。

[![Snowflake · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png)

## DESIGN.md + UX.md

Compare records and inspect the relevant detail together. Keep the selected item when returning. 把对照数据和详情放在同一视野，返回时保留选择。

[![Snowflake · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#snowflake`

`Inspect spike` → `May 03`

Open **Metering** and press Esc to return. In the UX version, inspect **Warehouse** alongside your work. Try **Focus** to hide the panel.

打开 **Metering**，按 Esc 返回。切到第二版，可在工作区旁核对 **Warehouse**，再点 **Focus** 收起资料区。

## Review · 设计评审

Align usage intervals with warehouse names. Let a selected interval reveal contributing queries and units.

冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

**Trade-off · 取舍**　An aggregate chart alone cannot explain a short spike.

**Check in your project · 项目验收**　Select a spike across midnight and verify both dates and the time zone in detail.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/snowflake.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Sentry](https://github.com/Billy775326/frontend-md/wiki/Example-sentry) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Supabase →](https://github.com/Billy775326/frontend-md/wiki/Example-supabase)
