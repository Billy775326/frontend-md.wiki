[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Clay · 数据补全预览

**Preview data enrichment**

彩色卡标记来源，原值与候选并排，只拒绝冲突字段。

## 1. Before · 模拟反例

Conflicting data gets overwritten · 冲突字段只能批量覆盖

![Clay · Conflicting data gets overwritten](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-before.png)

## 2. Layout · 界面设计

Rounded headings, saturated feature cards and playful illustrations distinguish inputs on white.

Give each provider a distinct source card. Show proposed additions beside original values before applying them.

![Clay · Keep original city](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Keep original city` → `City preserved`

![Clay · City preserved](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Automatic overwrite makes conflicting sources impossible to inspect.

**Check in your project · 项目验收**　Return two conflicting values for one field and keep the original without rejecting other additions.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/clay.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
