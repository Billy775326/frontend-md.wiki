[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Fintech & Crypto · 金融与加密货币

<a name="examples"></a>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Binance](https://github.com/Billy775326/frontend-md/wiki/Example-binance) | Monitor a market watchlist · 行情自选观察 |
| [Chase](https://github.com/Billy775326/frontend-md/wiki/Example-chase) | Compare account options · 账户方案比较 |
| [Coinbase](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase) | Review asset activity · 资产变动核对 |
| [Kraken](https://github.com/Billy775326/frontend-md/wiki/Example-kraken) | Set a threshold alert · 阈值提醒设置 |
| [Mastercard](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard) | Find a card benefit · 卡片权益查询 |
| [Mercury](https://github.com/Billy775326/frontend-md/wiki/Example-mercury) | Review incoming invoices · 待处理发票审核 |
| [NerdWallet](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet) | Compare cost scenarios · 费用方案比较 |
| [PayPal](https://github.com/Billy775326/frontend-md/wiki/Example-paypal) | Check a payment request · 收款请求核对 |
| [Ramp](https://github.com/Billy775326/frontend-md/wiki/Example-ramp) | Resolve missing receipts · 缺失凭据补交 |
| [Revolut](https://github.com/Billy775326/frontend-md/wiki/Example-revolut) | Switch account balances · 多账户余额切换 |
| [Square](https://github.com/Billy775326/frontend-md/wiki/Example-squareup) | Issue an itemized receipt · 明细收据生成 |
| [Stripe](https://github.com/Billy775326/frontend-md/wiki/Example-stripe) | Investigate webhook delivery · 事件投递排查 |
| [Wise](https://github.com/Billy775326/frontend-md/wiki/Example-wise) | Review a transfer quote · 转账报价复核 |

The first frame illustrates a fictional problem. Open any image to enlarge it. 首图是模拟反例，点击图片可放大。

## Binance · 行情自选观察

**Monitor a market watchlist**

Price has no freshness indicator · 行情没有更新时间

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Binance · Price has no freshness indicator](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-before.png) | ![Binance · Pause updates](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-ui.png) | ![Binance · Delayed](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-ux.png) |

**Try · 试一试**　`Pause updates` → `Delayed`

Use emphasis for the watched instrument and align timestamps with values. Mark delayed rows explicitly.

黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-binance) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

## Chase · 账户方案比较

**Compare account options**

Repeated calls obscure conditions · 申请按钮掩盖适用条件

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Chase · Repeated calls obscure conditions](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-before.png) | ![Chase · Everyday Plus](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-ui.png) | ![Chase · Plus selected](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-ux.png) |

**Try · 试一试**　`Everyday Plus` → `Plus selected`

Align conditions across options and place a single application step after selection.

蓝色用于浏览，绿色申请入口跟随选择，提交前显示对应条件。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-chase) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Coinbase · 资产变动核对

**Review asset activity**

Pending and settled are combined · 待入账金额混入余额

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Coinbase · Pending and settled are combined](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-before.png) | ![Coinbase · Complete transfer](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-ui.png) | ![Coinbase · Settled balance · 8](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-ux.png) |

**Try · 试一试**　`Complete transfer` → `Settled balance · 8`

Group activity by asset with unit and timestamp attached to every amount. Open a read-only receipt from the reference.

白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Kraken · 阈值提醒设置

**Set a threshold alert**

Threshold direction is missing · 阈值缺少触发方向

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Kraken · Threshold direction is missing](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-before.png) | ![Kraken · Below](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-ui.png) | ![Kraken · falls below](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-ux.png) |

**Try · 试一试**　`Below` → `falls below`

Group instrument, direction and threshold into a readable condition. Preview the alert sentence before saving.

紫色突出当前条件，保存前用完整语句复核方向和阈值。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-kraken) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts) · [↑ Index · 目录](#user-content-examples)

## Mastercard · 卡片权益查询

**Find a card benefit**

Eligibility is hidden behind imagery · 权益页面缺少地区条件

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Mastercard · Eligibility is hidden behind imagery](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-before.png) | ![Mastercard · Region B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-ui.png) | ![Mastercard · Unavailable in Region B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-ux.png) |

**Try · 试一试**　`Region B` → `Unavailable in Region B`

Let readers narrow benefits by region and card type. Keep eligibility and expiry beside the benefit name.

暖色分区突出权益，地区与卡种联动，适用条件和期限就近展示。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Mercury · 待处理发票审核

**Review incoming invoices**

Extracted text has no source beside it · 识别字段无法就近核对原件

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Mercury · Extracted text has no source beside it](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-before.png) | ![Mercury · Correct reference](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-ui.png) | ![Mercury · Reference matched](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-ux.png) |

**Try · 试一试**　`Correct reference` → `Reference matched`

Put the invoice beside extracted values, with a link from each field to its source line.

浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mercury) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## NerdWallet · 费用方案比较

**Compare cost scenarios**

Different periods share one comparison · 费用比较缺少统一周期

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![NerdWallet · Different periods share one comparison](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-before.png) | ![NerdWallet · 12 months](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-ui.png) | ![NerdWallet · 12-month totals](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-ux.png) |

**Try · 试一试**　`12 months` → `12-month totals`

Share one set of assumptions across options and expose the cost breakdown under each total.

薄荷色分区共享假设，调整周期后统一重算并展示明细。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## PayPal · 收款请求核对

**Check a payment request**

Equal amounts lack identity · 相同金额缺少请求方

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![PayPal · Equal amounts lack identity](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-before.png) | ![PayPal · Request 92](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-ui.png) | ![PayPal · Rina Patel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-ux.png) |

**Try · 试一试**　`Request 92` → `Rina Patel`

Keep requester identity, currency and purpose adjacent to the amount. Separate declining from continuing.

大号金额紧邻币种和请求方，同额请求在窄屏也能区分。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-paypal) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Ramp · 缺失凭据补交

**Resolve missing receipts**

One uploader for unrelated expenses · 上传区域无法区分费用归属

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Ramp · One uploader for unrelated expenses](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-before.png) | ![Ramp · Retry hotel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-ui.png) | ![Ramp · Hotel receipt attached](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-ux.png) |

**Try · 试一试**　`Retry hotel` → `Hotel receipt attached`

Filter expenses missing evidence and attach a receipt to the selected charge. Show upload progress within that record.

亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ramp) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Revolut · 多账户余额切换

**Switch account balances**

Color alone distinguishes accounts · 账户仅靠颜色区分

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Revolut · Color alone distinguishes accounts](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-before.png) | ![Revolut · Travel · EUR](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-ui.png) | ![Revolut · €820.00](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-ux.png) |

**Try · 试一试**　`Travel · EUR` → `€820.00`

Pair each colored selector with a currency code and account label. Update history and balance as one view.

彩色账户选择器配名称和币种，快速切换时余额与流水保持同一归属。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-revolut) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

## Square · 明细收据生成

**Issue an itemized receipt**

Preview omits quantities · 收据预览缺少数量

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Square · Preview omits quantities](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-before.png) | ![Square · Add one coffee](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-ui.png) | ![Square · $11.00](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-ux.png) |

**Try · 试一试**　`Add one coffee` → `$11.00`

Keep quantity, adjustments and totals aligned. Offer print and digital delivery after preview.

衬线店名与明细分层，预览后选择打印或电子送达，数量修改同步更新。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-squareup) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Stripe · 事件投递排查

**Investigate webhook delivery**

Event retry includes healthy endpoints · 重试整个事件会重复投递

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Stripe · Event retry includes healthy endpoints](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-before.png) | ![Stripe · Retry /billing](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-ui.png) | ![Stripe · Billing retry queued](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-ux.png) |

**Try · 试一试**　`Retry /billing` → `Billing retry queued`

Group attempts under one event identifier. Show response status and endpoint beside a scoped retry control.

靛色重试入口绑定具体端点，成功目标不重复投递。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-stripe) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [↑ Index · 目录](#user-content-examples)

## Wise · 转账报价复核

**Review a transfer quote**

Rate alone hides the amount received · 只显示汇率看不到实收金额

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Wise · Rate alone hides the amount received](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-before.png) | ![Wise · Refresh expired quote](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-ui.png) | ![Wise · €115.20](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-ux.png) |

**Try · 试一试**　`Refresh expired quote` → `€115.20`

Show sending and receiving amounts together with labeled fees and expiry. Require review of changed terms.

粗体并列两端金额，过期保留输入，更新费用后重新核对。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-wise) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
