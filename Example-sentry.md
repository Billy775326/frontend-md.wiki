[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Sentry · 重复异常分诊

**Prioritize recurring errors**

紫色背景突出当前异常组，事件数和影响人数分列，排序保留堆栈归属。

## 1. Before · 模拟反例

Event count hides user impact · 事件数无法代表受影响人数

![Sentry · Event count hides user impact](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-before.png)

## 2. Layout · 界面设计

Midnight violet and sharp lime create a strong focal contrast.

Use emphasis for the active error group. Keep affected users and event counts in separate columns with a sample stack below.

![Sentry · Sort by users](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Sort by users` → `Most users first`

![Sentry · Most users first](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Ranking by raw event count alone can bury broad impact.

**Check in your project · 项目验收**　Sort by affected users and verify the selected stack remains tied to the group.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/sentry.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
