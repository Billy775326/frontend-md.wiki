[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Airtable · 记录视图切换

**Switch record views**

色块区分视图，表格和画廊共享记录，切换后保留修改与选中项。

## 1. Before · 模拟反例

View copies hide record identity · 各视图副本缺少统一记录标识

![Airtable · View copies hide record identity](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-before.png)

## 2. Layout · 界面设计

White editorial space supports dense content while bold colored cards distinguish groups.

Use colored view selectors above a quiet grid. Keep one selected record when switching to a gallery.

![Airtable · Gallery](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Gallery` → `Gallery view`

![Airtable · Gallery view](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Separate record copies for each view make edits look inconsistent.

**Check in your project · 项目验收**　Edit a title in the gallery and open the grid. Verify the same identity and updated title.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/airtable.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
