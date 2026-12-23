[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Coinbase · 资产变动核对

**Review asset activity**

白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

## 1. Before · 模拟反例

Pending and settled are combined · 待入账金额混入余额

![Coinbase · Pending and settled are combined](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-before.png)

## 2. Layout · 界面设计

White surfaces and a single blue accent leave room for transaction detail.

Group activity by asset with unit and timestamp attached to every amount. Open a read-only receipt from the reference.

![Coinbase · Complete transfer](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Complete transfer` → `Settled balance · 8`

![Coinbase · Settled balance · 8](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Combining balances and pending changes into one number obscures status.

**Check in your project · 项目验收**　Open a pending item, then complete it in the fixture. The same reference updates once.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/coinbase.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
