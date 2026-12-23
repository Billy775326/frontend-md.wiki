[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Algolia · 搜索相关性调优

**Tune search relevance**

深色区固定查询，浅色双列对照排名，调权时保留原基线。

## 1. Before · 模拟反例

A single ranking hides movement · 单一排序看不到排名变化

![Algolia · A single ranking hides movement](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-before.png)

## 2. Layout · 界面设计

Midnight bands separate query context from pale, tightly headed result sections.

Pin a query above paired rankings. Mark moved results with their old and new ranks.

![Algolia · Boost title](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Boost title` → `Moved up 2`

![Algolia · Moved up 2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Reordering a single list hides regressions outside the top result.

**Check in your project · 项目验收**　Change a weight twice and verify both comparisons use the same baseline query.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/algolia.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
