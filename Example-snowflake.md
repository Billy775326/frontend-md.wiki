[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Snowflake · 计算用量核对

**Inspect compute usage**

**给参与者的任务**　这次导入跨了午夜。东八区的同事要查哪天、几点的记录？用量会改变吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A warehouse analyst reconciling overnight usage needs to place a spike on the right local day.

**体验目标**　冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

Both images show the result of **Inspect spike**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/snowflake-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/snowflake/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L208)

[![Snowflake · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png)

**Visual reference · 视觉参考**　Sky-blue actions on white and cool gray bands keep section boundaries clear.

## DESIGN.md + UX.md

Translate the whole cross-midnight interval to a single explicit offset. Keep the job ID and usage fixed while labels roll to the next date. 对整段跨日数据统一换算时区，日期随偏移更新，任务号和用量不变。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/snowflake-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/snowflake/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L262)

[![Snowflake · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#snowflake`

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

## Review · 设计评审

Align usage intervals with warehouse names. Let a selected interval reveal contributing queries and units.

**Trade-off · 取舍**　An aggregate chart alone cannot explain a short spike.

**Check in your project · 项目验收**　Select a spike across midnight and verify both dates and the time zone in detail.

**Study prompt · 用户验证**　For shift logs preserve the underlying instant. Ask which reporting day receives the peak in each zone.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/snowflake.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L469) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Sentry](https://github.com/Billy775326/frontend-md/wiki/Example-sentry) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Supabase →](https://github.com/Billy775326/frontend-md/wiki/Example-supabase)
