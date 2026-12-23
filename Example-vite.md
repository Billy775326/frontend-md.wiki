[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Vite · 构建耗时分析

**Identify a slow build step**

暗色分格按统一刻度展示耗时，键盘选中分段后核对插件与明细。

## 1. Before · 模拟反例

Total hides the slow stage · 总时长无法说明慢在哪一步

![Vite · Total hides the slow stage](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-before.png)

## 2. Layout · 界面设计

Violet emphasis and hairline cells divide a dark canvas into measurable sections.

Align timings on a shared scale. Select a segment for the plugin and elapsed time, with a textual breakdown below.

![Vite · Inspect transform](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Inspect transform` → `plugin: styles`

![Vite · plugin: styles](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A single animated total conceals where time was spent.

**Check in your project · 项目验收**　Select the slowest segment by keyboard and verify its plugin and duration match the breakdown.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/vite.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
