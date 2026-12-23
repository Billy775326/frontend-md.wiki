[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Snowflake · 计算用量核对

**Inspect compute usage**

冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

## 1. Before · 模拟反例

Usage total hides the spike · 汇总用量掩盖短期峰值

![Snowflake · Usage total hides the spike](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-before.png)

## 2. Layout · 界面设计

Sky-blue actions on white and cool gray bands keep section boundaries clear.

Align usage intervals with warehouse names. Let a selected interval reveal contributing queries and units.

![Snowflake · Inspect spike](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Inspect spike` → `May 03`

![Snowflake · May 03](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　An aggregate chart alone cannot explain a short spike.

**Check in your project · 项目验收**　Select a spike across midnight and verify both dates and the time zone in detail.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/snowflake.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
