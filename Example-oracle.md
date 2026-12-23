[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Oracle · 采购单据核对

**Reconcile purchase records**

暖灰分层并排核对订单、收货与发票，展开差异仍保留原值。

## 1. Before · 模拟反例

Values are split across tabs · 不同单据需要来回切换

![Oracle · Values are split across tabs](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-before.png)

## 2. Layout · 界面设计

A ladder of warm grays separates nested records with minimal chromatic distraction.

Align order, receipt and invoice values. Expand a mismatch in place with its source document.

![Oracle · Inspect mismatch](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Inspect mismatch` → `Receipt R-12`

![Oracle · Receipt R-12](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Separate tabs force operators to memorize amounts.

**Check in your project · 项目验收**　Expand a quantity mismatch and verify all three source values stay visible.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/oracle.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
