[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# PlanetScale · 数据库分支差异检查

**Compare schema branches**

等宽差异区固定源和目标，交换分支后对应列的增减方向翻转。

## 1. Before · 模拟反例

No direction for a schema change · 缺少源分支和目标分支

![PlanetScale · No direction for a schema change](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-before.png)

## 2. Layout · 界面设计

One-size monospace, dotted rules and ASCII diagrams favor line-by-line inspection.

Keep source and target pinned above a schema diff. Group changed columns under their table.

![PlanetScale · Swap branches](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Swap branches` → `DROP COLUMN`

![PlanetScale · DROP COLUMN](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A count of changed tables alone hides destructive column changes.

**Check in your project · 项目验收**　Swap source and target and verify an added column becomes a removal.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/planetscale.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
