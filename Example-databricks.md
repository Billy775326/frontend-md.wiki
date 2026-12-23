[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Databricks · 数据血缘追溯

**Trace a dataset upstream**

暖灰分区固定数据集，等宽路径逐层追溯，返回时保留版本。

## 1. Before · 模拟反例

Lineage has no path back · 血缘关系没有返回路径

![Databricks · Lineage has no path back](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-before.png)

## 2. Layout · 界面设计

Warm stone sections alternate with navy teal. Mono labels distinguish technical names.

Keep the selected dataset in a fixed header and let people step through upstream jobs with a path back.

![Databricks · Trace upstream](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Trace upstream` → `orders_raw`

![Databricks · orders_raw](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　An expanded graph of all branches overwhelms a single investigation.

**Check in your project · 项目验收**　Follow two ancestors, then step back to the same version of the intermediate dataset.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/databricks.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
