[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# IBM · 跨行比较监测批次

**Compare monitoring runs**

平面表格对齐批次与时间，任务名进入详情，避免重复入口挤占数据列。

## 1. Before · 模拟反例

Duplicate links and competing row actions · 入口重复，低频操作挤占信息列

![IBM · Duplicate links and competing row actions](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-before.png)

## 2. Layout · 界面设计

The [IBM visual reference](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ibm/DESIGN.md) describes flat tiers, a blue accent, square controls and gray dividers. Its Known Gaps section explicitly leaves out product data tables. The following behavior is our proposal. Use the host application's table, layer and focus conventions.

Use the task name as the single route to its result.

![IBM · Search visibility](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Search visibility` → `Task #2`

![IBM · Task #2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Repeated row menus would cost space without helping this comparison task. If operators routinely edit across rows, test a direct row action against this placement. Measure time and mistakes for both comparison and maintenance.

**Check in your project · 项目验收**　Compare two counts without opening detail, then inspect one task, cancel a rename and return to the same name. In the active list, each row has exactly one interactive target for this single-model fixture.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/ibm.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
