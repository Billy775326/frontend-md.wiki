[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Binance · 行情自选观察

**Monitor a market watchlist**

黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

## 1. Before · 模拟反例

Price has no freshness indicator · 行情没有更新时间

![Binance · Price has no freshness indicator](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-before.png)

## 2. Layout · 界面设计

A bright yellow signal on near-black surfaces draws attention within dense numerical rows.

Use emphasis for the watched instrument and align timestamps with values. Mark delayed rows explicitly.

![Binance · Pause updates](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Pause updates` → `Delayed`

![Binance · Delayed](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A continuously resorted grid moves targets beneath the pointer.

**Check in your project · 项目验收**　Freeze one feed and update another. The stale row keeps its timestamp and position.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/binance.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
