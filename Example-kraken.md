[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Kraken · 阈值提醒设置

**Set a threshold alert**

紫色突出当前条件，保存前用完整语句复核方向和阈值。

## 1. Before · 模拟反例

Threshold direction is missing · 阈值缺少触发方向

![Kraken · Threshold direction is missing](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-before.png)

## 2. Layout · 界面设计

Purple emphasis on white gives the active rule a clear focal point.

Group instrument, direction and threshold into a readable condition. Preview the alert sentence before saving.

![Kraken · Below](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Below` → `falls below`

![Kraken · falls below](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　An isolated numeric input leaves the comparison direction ambiguous.

**Check in your project · 项目验收**　Change above to below and verify the preview and saved rule match.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/kraken.md) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
