[All 134 · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [Offline guide · 本地体验](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/README.md)

# Fintech & Crypto · 金融与加密货币

Each first frame is a reconstructed counterexample. Click an image to enlarge. 首图是用于说明问题的模拟反例，点击图片可放大。

## Binance · 行情自选观察

[Monitor a market watchlist](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/binance.md) · Price has no freshness indicator · 行情没有更新时间

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Binance · Price has no freshness indicator](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-before.png) | ![Binance · Pause updates](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-ui.png) | ![Binance · Delayed](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-ux.png) |

**Try · 试一试**　`Pause updates` → `Delayed`

黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

## Chase · 账户方案比较

[Compare account options](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/chase.md) · Repeated calls obscure conditions · 申请按钮掩盖适用条件

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Chase · Repeated calls obscure conditions](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-before.png) | ![Chase · Everyday Plus](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-ui.png) | ![Chase · Plus selected](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-ux.png) |

**Try · 试一试**　`Everyday Plus` → `Plus selected`

蓝色用于浏览，绿色申请入口跟随选择，提交前显示对应条件。

## Coinbase · 资产变动核对

[Review asset activity](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/coinbase.md) · Pending and settled are combined · 待入账金额混入余额

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Coinbase · Pending and settled are combined](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-before.png) | ![Coinbase · Complete transfer](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-ui.png) | ![Coinbase · Settled balance · 8](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-ux.png) |

**Try · 试一试**　`Complete transfer` → `Settled balance · 8`

白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

## Kraken · 阈值提醒设置

[Set a threshold alert](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/kraken.md) · Threshold direction is missing · 阈值缺少触发方向

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Kraken · Threshold direction is missing](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-before.png) | ![Kraken · Below](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-ui.png) | ![Kraken · falls below](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-ux.png) |

**Try · 试一试**　`Below` → `falls below`

紫色突出当前条件，保存前用完整语句复核方向和阈值。

## Mastercard · 卡片权益查询

[Find a card benefit](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/mastercard.md) · Eligibility is hidden behind imagery · 权益页面缺少地区条件

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Mastercard · Eligibility is hidden behind imagery](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-before.png) | ![Mastercard · Region B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-ui.png) | ![Mastercard · Unavailable in Region B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-ux.png) |

**Try · 试一试**　`Region B` → `Unavailable in Region B`

暖色分区突出权益，地区与卡种联动，适用条件和期限就近展示。

## Mercury · 待处理发票审核

[Review incoming invoices](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/mercury.md) · Extracted text has no source beside it · 识别字段无法就近核对原件

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Mercury · Extracted text has no source beside it](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-before.png) | ![Mercury · Correct reference](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-ui.png) | ![Mercury · Reference matched](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-ux.png) |

**Try · 试一试**　`Correct reference` → `Reference matched`

浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

## NerdWallet · 费用方案比较

[Compare cost scenarios](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/nerdwallet.md) · Different periods share one comparison · 费用比较缺少统一周期

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![NerdWallet · Different periods share one comparison](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-before.png) | ![NerdWallet · 12 months](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-ui.png) | ![NerdWallet · 12-month totals](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-ux.png) |

**Try · 试一试**　`12 months` → `12-month totals`

薄荷色分区共享假设，调整周期后统一重算并展示明细。

## PayPal · 收款请求核对

[Check a payment request](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/paypal.md) · Equal amounts lack identity · 相同金额缺少请求方

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![PayPal · Equal amounts lack identity](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-before.png) | ![PayPal · Request 92](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-ui.png) | ![PayPal · Rina Patel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-ux.png) |

**Try · 试一试**　`Request 92` → `Rina Patel`

大号金额紧邻币种和请求方，同额请求在窄屏也能区分。

## Ramp · 缺失凭据补交

[Resolve missing receipts](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/ramp.md) · One uploader for unrelated expenses · 上传区域无法区分费用归属

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Ramp · One uploader for unrelated expenses](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-before.png) | ![Ramp · Retry hotel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-ui.png) | ![Ramp · Hotel receipt attached](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-ux.png) |

**Try · 试一试**　`Retry hotel` → `Hotel receipt attached`

亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

## Revolut · 多账户余额切换

[Switch account balances](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/revolut.md) · Color alone distinguishes accounts · 账户仅靠颜色区分

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Revolut · Color alone distinguishes accounts](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-before.png) | ![Revolut · Travel · EUR](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-ui.png) | ![Revolut · €820.00](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-ux.png) |

**Try · 试一试**　`Travel · EUR` → `€820.00`

彩色账户选择器配名称和币种，快速切换时余额与流水保持同一归属。

## Square · 明细收据生成

[Issue an itemized receipt](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/squareup.md) · Preview omits quantities · 收据预览缺少数量

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Square · Preview omits quantities](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-before.png) | ![Square · Add one coffee](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-ui.png) | ![Square · $11.00](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-ux.png) |

**Try · 试一试**　`Add one coffee` → `$11.00`

衬线店名与明细分层，预览后选择打印或电子送达，数量修改同步更新。

## Stripe · 事件投递排查

[Investigate webhook delivery](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/stripe.md) · Event retry includes healthy endpoints · 重试整个事件会重复投递

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Stripe · Event retry includes healthy endpoints](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-before.png) | ![Stripe · Retry /billing](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-ui.png) | ![Stripe · Billing retry queued](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-ux.png) |

**Try · 试一试**　`Retry /billing` → `Billing retry queued`

靛色重试入口绑定具体端点，成功目标不重复投递。

## Wise · 转账报价复核

[Review a transfer quote](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/wise.md) · Rate alone hides the amount received · 只显示汇率看不到实收金额

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Wise · Rate alone hides the amount received](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-before.png) | ![Wise · Refresh expired quote](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-ui.png) | ![Wise · €115.20](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-ux.png) |

**Try · 试一试**　`Refresh expired quote` → `€115.20`

粗体并列两端金额，过期保留输入，更新费用后重新核对。

[Back to all categories · 返回分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
