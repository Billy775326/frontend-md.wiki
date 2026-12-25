**Snowflake · 计算用量核对**

**Inspect compute usage**　Translate the whole cross-midnight interval to a single explicit offset. Keep the job ID and usage fixed while labels roll to the next date. 对整段跨日数据统一换算时区，日期随偏移更新，任务号和用量不变。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　这次导入跨了午夜。东八区的同事要查哪天、几点的记录？用量会改变吗？

<a name="example-snowflake"></a>

**Same action · 同一步操作**　`Inspect spike` → `May 03`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png" width="49%" align="top" alt="Snowflake · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png" width="49%" align="top" alt="Snowflake · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png" width="100%" align="top" alt="Snowflake · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png" width="100%" align="top" alt="Snowflake · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-snowflake)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Warehouse usage**
>
> Inspect a usage spike across the midnight boundary.

**Base example · 基础示例**　`Inspect spike` → `May 03`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
22:00
2 units
23:00
9 units
00:00
7 units
Warehouse 08 · UTC
Overview
May 02 23:45 — May 03 00:15 UTC
Import job 918 · 6 units
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/snowflake/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/snowflake-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L208)

**Visual reference · 视觉参考**　Sky-blue actions on white and cool gray bands keep section boundaries clear.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

**Same action · 同一步操作**　`Inspect spike` → `May 03`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Use UTC+08
22:00
2 units
23:00
9 units
00:00
7 units
Warehouse 08 · UTC
Overview
May 02 23:45 — May 03 00:15 UTC
Import job 918 · 6 units
22:00
2 units
23:00
9 units
00:00
7 units
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/snowflake/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/snowflake-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L262)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A warehouse analyst reconciling overnight usage needs to place a spike on the right local day.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#snowflake`

Reset before each trial. Keep the steps within a trial together. Open **Metering** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Metering**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　展开跨日峰值，切到东八区再切回，核对时间变动和用量不变。

`Inspect spike` → `Use UTC+08` → `Return to UTC`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L153)

**Separate trial · 重置后另试**

**UX.md**　`Use UTC+08` → `06:00`　·　Undo / 返回　`Return to UTC`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Return to UTC
06:00
2 units
07:00
9 units
08:00
7 units
Warehouse 08 · UTC+08
Inspect spike
Hourly usage
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Label the peak interval on the cool usage axis. A range crossing midnight needs both dates and the reporting zone in the detail.

峰值绑定时间区间，跨日同时标明两端日期和时区。

Align usage intervals with warehouse names. Let a selected interval reveal contributing queries and units.

**Trade-off · 取舍**　An aggregate chart alone cannot explain a short spike.

**Check in your project · 项目验收**　Select a spike across midnight and verify both dates and the time zone in detail.

**Study prompt · 用户验证**　For shift logs preserve the underlying instant. Ask which reporting day receives the peak in each zone.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Sentry](https://github.com/Billy775326/frontend-md/wiki/Example-sentry) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-snowflake) · [Supabase →](https://github.com/Billy775326/frontend-md/wiki/Example-supabase)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/snowflake.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L469) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-snowflake)
