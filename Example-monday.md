[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# monday.com · 工作状态快速更新

**Update work status inline**

多色状态格直接切换并显示文字，保存失败只还原对应行。

## 1. Before · 模拟反例

A routine update opens a full form · 高频状态更新需要打开整张表单

![monday.com · A routine update opens a full form](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-before.png)

## 2. Layout · 界面设计

Multiple status colors coexist with a distinct indigo action accent.

Put a labeled status picker directly in the status cell. Announce the result and restore the old value on rejection.

![monday.com · Mark ready](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Mark ready` → `Preview · Ready`

![monday.com · Preview · Ready](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A full editor for each routine change slows sequential updates.

**Check in your project · 项目验收**　Change two rows and reject the second. Only its previous status returns.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/monday.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
