[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Raycast · 键盘命令启动

**Launch a keyboard command**

深色命令面板聚焦搜索，键盘选择与执行对象一致，危险命令单独确认。

## 1. Before · 模拟反例

Commands sit behind nested menus · 高频命令藏在多级菜单

![Raycast · Commands sit behind nested menus](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-before.png)

## 2. Layout · 界面设计

Thin dark frames and compact command cards put the query and results in one small area.

Focus search immediately. Show the highlighted action and shortcut together, with a second decision for destructive commands.

![Raycast · Open calendar](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Open calendar` → `Calendar opened`

![Raycast · Calendar opened](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A nested toolbar forces a pointer detour for common commands.

**Check in your project · 项目验收**　Filter, move down twice and press Enter. Only the highlighted command is chosen and Escape returns focus.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/raycast.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
