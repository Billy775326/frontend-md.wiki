[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# PayPal · 收款请求核对

**Check a payment request**

大号金额紧邻币种和请求方，同额请求在窄屏也能区分。

## 1. Before · 模拟反例

Equal amounts lack identity · 相同金额缺少请求方

![PayPal · Equal amounts lack identity](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-before.png)

## 2. Layout · 界面设计

Bold black type on white makes a single amount prominent against occasional colored sections.

Keep requester identity, currency and purpose adjacent to the amount. Separate declining from continuing.

![PayPal · Request 92](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Request 92` → `Rina Patel`

![PayPal · Rina Patel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　An oversize amount alone can hide a mistaken recipient.

**Check in your project · 项目验收**　Review two requests for the same amount. Their identities and references remain distinguishable at mobile width.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/paypal.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
