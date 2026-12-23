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

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/snowflake/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L262)

**UX.md**　`Use UTC+08` → `06:00`　·　Undo / 返回　`Return to UTC`

Translate the whole cross-midnight interval to a single explicit offset. Keep the job ID and usage fixed while labels roll to the next date. 对整段跨日数据统一换算时区，日期随偏移更新，任务号和用量不变。

[![Snowflake · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#snowflake`

`Inspect spike` → `May 03`

Reset the UX version before trying the second image. **UX.md**　`Use UTC+08` → `06:00`　·　Undo / 返回　`Return to UTC`

切换到第二版并重置，再按上面的操作复现右图。打开 **Metering**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Align usage intervals with warehouse names. Let a selected interval reveal contributing queries and units.

冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

**Trade-off · 取舍**　An aggregate chart alone cannot explain a short spike.

**Check in your project · 项目验收**　Select a spike across midnight and verify both dates and the time zone in detail.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/snowflake.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Sentry](https://github.com/Billy775326/frontend-md/wiki/Example-sentry) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Supabase →](https://github.com/Billy775326/frontend-md/wiki/Example-supabase)
