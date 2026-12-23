[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Prisma · 数据模型关系查看

**Inspect model relations**

白色卡片只展开相邻关系，自引用可逐级返回，避免无限展开。

## 1. Before · 模拟反例

Relations hide traversal history · 关联视图不保留上级对象

![Prisma · Relations hide traversal history](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-before.png)

## 2. Layout · 界面设计

Soft white cards on a subtle paper texture give related objects distinct boundaries.

Show a selected model with its immediate relations. Follow a relation to the matching field and retain a breadcrumb.

![Prisma · Follow manager](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Follow manager` → `manager.manager`

![Prisma · manager.manager](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Rendering every relation at once obscures field names in a large schema.

**Check in your project · 项目验收**　Follow a self-reference twice and navigate back without growing an infinite tree.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/prisma.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
