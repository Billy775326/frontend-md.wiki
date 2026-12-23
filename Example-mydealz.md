[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# mydealz · 优惠有效性核对

**Check whether an offer still applies**

白色信息卡分开展示热度和有效性，过期保留评价并移除兑换入口。

## 1. Before · 模拟反例

Popularity looks like availability · 热度无法说明优惠是否有效

![mydealz · Popularity looks like availability](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-before.png)

## 2. Layout · 界面设计

A dense white card feed and recurring green cues support scanning many short-lived offers.

Keep merchant, conditions and expiry on the card. Separate community opinion from verified availability.

![mydealz · Expire offer](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Expire offer` → `Offer ended`

![mydealz · Offer ended](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A vote count alone can make an expired offer look current.

**Check in your project · 项目验收**　Expire a popular offer and verify its vote history remains while the redemption action disappears.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/mydealz.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
