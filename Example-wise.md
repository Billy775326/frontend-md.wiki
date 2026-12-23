[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Wise · 转账报价复核

**Review a transfer quote**

粗体并列两端金额，过期保留输入，更新费用后重新核对。

## 1. Before · 模拟反例

Rate alone hides the amount received · 只显示汇率看不到实收金额

![Wise · Rate alone hides the amount received](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-before.png)

## 2. Layout · 界面设计

Heavy display numbers and lime accents create a hierarchy for paired amounts.

Show sending and receiving amounts together with labeled fees and expiry. Require review of changed terms.

![Wise · Refresh expired quote](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Refresh expired quote` → `€115.20`

![Wise · €115.20](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A single large rate can obscure the net amount.

**Check in your project · 项目验收**　Expire a quote during review. Preserve the entered amount and display revised terms before proceeding.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/wise.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
