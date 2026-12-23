[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Ramp · 缺失凭据补交

**Resolve missing receipts**

亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

## 1. Before · 模拟反例

One uploader for unrelated expenses · 上传区域无法区分费用归属

![Ramp · One uploader for unrelated expenses](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-before.png)

## 2. Layout · 界面设计

Neutral stone surfaces and one acid-lime action give a queue a clear next step.

Filter expenses missing evidence and attach a receipt to the selected charge. Show upload progress within that record.

![Ramp · Retry hotel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Retry hotel` → `Hotel receipt attached`

![Ramp · Hotel receipt attached](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A single undifferentiated upload area risks attaching files to the wrong expense.

**Check in your project · 项目验收**　Start two uploads, fail one and retry it. Only the intended record changes.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/ramp.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
