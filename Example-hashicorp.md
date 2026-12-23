[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# HashiCorp · 基础设施变更审核

**Review infrastructure changes**

产品色标识工具，文字区分增减，筛选删除项仍能看到整体变更量。

## 1. Before · 模拟反例

Counts conceal affected resources · 总数掩盖移除对象

![HashiCorp · Counts conceal affected resources](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-before.png)

## 2. Layout · 界面设计

Product-specific accents divide a black canvas into recognizable tool contexts.

Show environment and affected resources above the plan. Use text and symbols for additions and removals.

![HashiCorp · Removals only](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Removals only` → `1 of 3 changes`

![HashiCorp · 1 of 3 changes](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Reusing product colors for severity creates ambiguous warnings.

**Check in your project · 项目验收**　Filter to removals and confirm the overall pending count remains visible.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/hashicorp.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
