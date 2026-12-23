[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Zapier · 自动化步骤验证

**Test an automation step**

暖色步骤区展示输入、映射与结果，上游修改后标出待重测的下游步骤。

## 1. Before · 模拟反例

No way to test a single step · 运行全部无法隔离单步影响

![Zapier · No way to test a single step](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-before.png)

## 2. Layout · 界面设计

Warm cream sections and coffee-colored text make a sequence easy to divide into readable steps.

Show a sample input, mapping and test result in the selected step. Mark dependent previews stale after upstream edits.

![Zapier · Change source field](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Change source field` → `Retest required`

![Zapier · Retest required](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　One run-all action makes side effects difficult to isolate.

**Check in your project · 项目验收**　Change an upstream field and verify affected steps require a fresh test before activation.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/zapier.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
