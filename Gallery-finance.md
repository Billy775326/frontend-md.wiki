[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Fintech & Crypto · 金融与加密货币

<a name="examples"></a>

<details>
<summary>Browse 13 examples · 按任务选择示例（13）</summary>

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

</details>

Make identity, units, timing and commitment visible together. Separate calculation, review and settlement.

把对象、金额单位、时间和生效条件放在一起，区分试算、复核与实际入账。

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## Binance · 行情自选观察

**Monitor a market watchlist**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/binance/UX.md)

**User journey · 用户旅程**　An observer needs to identify which of two simulated quotes is stale without losing the selected row.

**体验目标**　黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

Both images show the result of **Pause updates**. 两版在同一步截图，其他操作见下方试走路径。

Keep the watched instrument fixed. Compare quote timestamps directly so readers can distinguish a stale row from a market move.

**Base example · 基础示例**　`Pause updates` → `Delayed`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/binance-design.png)

**Same action · 同一步操作**　`Pause updates` → `Delayed`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/binance-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Binance · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png) | [![Binance · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Pause updates</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Feed settings**，按 Esc 返回，核对操作结果是否保留。

暂停更新，对照两行时间，再恢复并核对延迟标志。

`Pause updates` → `Compare timestamps` → `Resume feed`

**UX.md**　`Compare timestamps` → `Quotes aligned`　·　Undo / 返回　`Hide timing`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-binance) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L1) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

## Chase · 账户方案比较

**Compare account options**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/chase/UX.md)

**User journey · 用户旅程**　A visitor comparing fictional accounts wants to check the selected minimum before proceeding.

**体验目标**　蓝色用于浏览，绿色申请入口跟随选择，提交前显示对应条件。

Both images show the result of **Everyday Plus**. 两版在同一步截图，其他操作见下方试走路径。

Compare the minimum requirement before opening an application. Retain the selected product and show its threshold again at review.

**Base example · 基础示例**　`Everyday Plus` → `Plus selected`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/chase-design.png)

**Same action · 同一步操作**　`Everyday Plus` → `Plus selected`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/chase-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Chase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png) | [![Chase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Everyday Plus</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Account terms**，按 Esc 返回，核对操作结果是否保留。

查看基础账户门槛，切到 Plus，核对条件，再切回无需最低额的选项。

`Review account minimum` → `Everyday Plus` → `Everyday`

**UX.md**　`Review account minimum` → `Everyday · No minimum`　·　Undo / 返回　`Close requirements`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L12)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-chase) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L16) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Coinbase · 资产变动核对

**Review asset activity**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/coinbase/UX.md)

**User journey · 用户旅程**　A wallet owner wants to reconcile a pending transfer with the settled balance exactly once.

**体验目标**　白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

Both images show the result of **Complete transfer**. 两版在同一步截图，其他操作见下方试走路径。

Reconcile the balance by transaction ID. Move the transfer from pending to settled only once and show the arithmetic on the receipt.

**Base example · 基础示例**　`Complete transfer` → `Settled balance · 8`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/coinbase-design.png)

**Same action · 同一步操作**　`Complete transfer` → `Settled balance · 8`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/coinbase-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Coinbase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png) | [![Coinbase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Complete transfer</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Wallet details**，按 Esc 返回，核对操作结果是否保留。

先看待处理凭据，完成转账模拟，核对同一编号和余额，再重放。

`View TR-907 receipt` → `Complete transfer` → `Replay pending status`

**UX.md**　`View TR-907 receipt` → `Pending · 3 AUR`　·　Undo / 返回　`Close receipt`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L35)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L27) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Kraken · 阈值提醒设置

**Set a threshold alert**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/kraken/UX.md)

**User journey · 用户旅程**　A user drafting a simulated price alert needs to understand strict inequality at the threshold.

**体验目标**　紫色突出当前条件，保存前用完整语句复核方向和阈值。

Both images show the result of **Below**. 两版在同一步截图，其他操作见下方试走路径。

Test the direction with prices on either side of the threshold and at equality. Keep the test separate from enabling notifications.

**Base example · 基础示例**　`Below` → `falls below`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/kraken-design.png)

**Same action · 同一步操作**　`Below` → `falls below`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/kraken-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Kraken · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png) | [![Kraken · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Below</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Alert details**，按 Esc 返回，核对操作结果是否保留。

切成低于条件，测试临界值，再切成高于，核对等于阈值时的结果。

`Below` → `Test threshold` → `Above`

**UX.md**　`Test threshold` → `$100 · No alert`　·　Undo / 返回　`Close test`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L54)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-kraken) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L42) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts) · [↑ Index · 目录](#user-content-examples)

## Mastercard · 卡片权益查询

**Find a card benefit**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mastercard/UX.md)

**User journey · 用户旅程**　A traveler wants to check whether the same sample benefit applies in a different region.

**体验目标**　暖色分区突出权益，地区与卡种联动，适用条件和期限就近展示。

Both images show the result of **Region B**. 两版在同一步截图，其他操作见下方试走路径。

Compare regional restrictions against one fixed card. Show expiry with the eligible region and exclusion with the other region.

**Base example · 基础示例**　`Region B` → `Unavailable in Region B`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mastercard-design.png)

**Same action · 同一步操作**　`Region B` → `Unavailable in Region B`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mastercard-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Mastercard · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png) | [![Mastercard · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Region B</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip details**，按 Esc 返回，核对操作结果是否保留。

切换到 B 区，查看地区差别，回到 A 区确认适用条件。

`Region B` → `Compare regions` → `Region A`

**UX.md**　`Compare regions` → `B · Excluded`　·　Undo / 返回　`Hide regions`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L74)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L53) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Mercury · 待处理发票审核

**Review incoming invoices**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mercury/UX.md)

**User journey · 用户旅程**　A bookkeeper comparing an OCR result to an invoice needs to fix just the first character.

**体验目标**　浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

Both images show the result of **Correct reference**. 两版在同一步截图，其他操作见下方试走路径。

Isolate the ambiguous first glyph at document scale. Refresh only the extracted character after correction, preserving the original scan.

**Base example · 基础示例**　`Correct reference` → `Reference matched`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mercury-design.png)

**Same action · 同一步操作**　`Correct reference` → `Reference matched`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mercury-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Mercury · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png) | [![Mercury · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Correct reference</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Invoice notes**，按 Esc 返回，核对操作结果是否保留。

放大首字符，更正编号，再撤销并核对扫描件保持原样。

`Magnify first character` → `Correct reference` → `Undo correction`

**UX.md**　`Magnify first character` → `Scan · B`　·　Undo / 返回　`Fit reference`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L97)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mercury) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L67) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## NerdWallet · 费用方案比较

**Compare cost scenarios**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/nerdwallet/UX.md)

**User journey · 用户旅程**　A reader comparing sample plans needs to tell a monthly gap from a full-year difference.

**体验目标**　薄荷色分区共享假设，调整周期后统一重算并展示明细。

Both images show the result of **12 months**. 两版在同一步截图，其他操作见下方试走路径。

Compare the difference using the same term for both plans. Include the multiplier so switching periods cannot hide a change of units.

**Base example · 基础示例**　`12 months` → `12-month totals`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nerdwallet-design.png)

**Same action · 同一步操作**　`12 months` → `12-month totals`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nerdwallet-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![NerdWallet · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png) | [![NerdWallet · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png) |

<details>
<summary>Try both pages · 试一试　12 months</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Assumptions**，按 Esc 返回，核对操作结果是否保留。

展开月差额，切换十二个月，核对年差额后回到单月。

`Calculate difference` → `12 months` → `1 month`

**UX.md**　`Calculate difference` → `1 × $4 = $4`　·　Undo / 返回　`Hide calculation`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L112)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L80) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## PayPal · 收款请求核对

**Check a payment request**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/paypal/UX.md)

**User journey · 用户旅程**　A recipient has two equal requests and must find the one for train tickets by requester and ID.

**体验目标**　大号金额紧邻币种和请求方，同额请求在窄屏也能区分。

Both images show the result of **Request 92**. 两版在同一步截图，其他操作见下方试走路径。

Resolve equal amounts by requester and purpose. Show the selected request ID with the currency in the review step, including on phones.

**Base example · 基础示例**　`Request 92` → `Rina Patel`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/paypal-design.png)

**Same action · 同一步操作**　`Request 92` → `Rina Patel`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/paypal-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![PayPal · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png) | [![PayPal · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Request 92</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

先核对 91 的请求人，切到 92 找出车票，再回到原请求。

`Verify requester` → `Request 92` → `Request 91`

**UX.md**　`Verify requester` → `Evan Park · #91`　·　Undo / 返回　`Close verification`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L127)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-paypal) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L91) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Ramp · 缺失凭据补交

**Resolve missing receipts**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/ramp/UX.md)

**User journey · 用户旅程**　A traveler wants to retry one failed upload without touching receipts that already succeeded.

**体验目标**　亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

Both images show the result of **Retry hotel**. 两版在同一步截图，其他操作见下方试走路径。

Filter the queue to failed files while retaining the affected expense. On successful retry replace the empty queue with an explicit completion state.

**Base example · 基础示例**　`Retry hotel` → `Hotel receipt attached`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ramp-design.png)

**Same action · 同一步操作**　`Retry hotel` → `Hotel receipt attached`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ramp-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Ramp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png) | [![Ramp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Retry hotel</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip report**，按 Esc 返回，核对操作结果是否保留。

筛选失败收据，重试酒店发票，查看空结果，再还原失败场景。

`Failed receipts only` → `Retry hotel` → `Replay upload`

**UX.md**　`Failed receipts only` → `1 file needs attention`　·　Undo / 返回　`Show all expenses`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L148)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ramp) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L103) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Revolut · 多账户余额切换

**Switch account balances**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/revolut/UX.md)

**User journey · 用户旅程**　A traveler sharing a screen needs to switch accounts without disclosing balances or line amounts.

**体验目标**　彩色账户选择器配名称和币种，快速切换时余额与流水保持同一归属。

Both images show the result of **Travel · EUR**. 两版在同一步截图，其他操作见下方试走路径。

Offer a discreet balance view while retaining account and currency labels. Keep amounts masked during account changes and restore the active ledger only.

**Base example · 基础示例**　`Travel · EUR` → `€820.00`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/revolut-design.png)

**Same action · 同一步操作**　`Travel · EUR` → `€820.00`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/revolut-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Revolut · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png) | [![Revolut · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Travel · EUR</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Wallet notes**，按 Esc 返回，核对操作结果是否保留。

隐藏金额，切换欧元旅行账户，回到英镑账户再显示金额。

`Hide amounts` → `Travel · EUR` → `Daily · GBP` → `Reveal amounts`

**UX.md**　`Hide amounts` → `••••`　·　Undo / 返回　`Reveal amounts`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L171)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-revolut) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L117) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

## Square · 明细收据生成

**Issue an itemized receipt**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/squareup/UX.md)

**User journey · 用户旅程**　A cashier changing the quantity needs the receipt preview to match the current basket.

**体验目标**　衬线店名与明细分层，预览后选择打印或电子送达，数量修改同步更新。

Both images show the result of **Add one coffee**. 两版在同一步截图，其他操作见下方试走路径。

Let the cashier check the print copy before handoff. Update line extensions, item count and total on each quantity change.

**Base example · 基础示例**　`Add one coffee` → `$11.00`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/squareup-design.png)

**Same action · 同一步操作**　`Add one coffee` → `$11.00`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/squareup-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Square · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png) | [![Square · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Add one coffee</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Order details**，按 Esc 返回，核对操作结果是否保留。

先预览小票，加一杯咖啡，核对数量与金额，再减回。

`Print preview` → `Add one coffee` → `Remove extra coffee`

**UX.md**　`Print preview` → `2 items`　·　Undo / 返回　`Back to register`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L181)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-squareup) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L131) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Stripe · 事件投递排查

**Investigate webhook delivery**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/stripe/UX.md)

**User journey · 用户旅程**　An integrator needs to retry a single failed webhook without redelivering an accepted endpoint.

**体验目标**　靛色重试入口绑定具体端点，成功目标不重复投递。

Both images show the result of **Retry /billing**. 两版在同一步截图，其他操作见下方试走路径。

Preview the failed endpoint separately from delivered targets. Mark queued delivery as pending until a response arrives and preserve the event ID.

**Base example · 基础示例**　`Retry /billing` → `Billing retry queued`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/stripe-design.png)

**Same action · 同一步操作**　`Retry /billing` → `Billing retry queued`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/stripe-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Stripe · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png) | [![Stripe · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Retry /billing</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Event payload**，按 Esc 返回，核对操作结果是否保留。

核对重发范围，只重试账单端点，检查订单端点次数，再重放。

`Review retry scope` → `Retry /billing` → `Replay failure`

**UX.md**　`Review retry scope` → `Excluded · /orders`　·　Undo / 返回　`Close scope`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L206)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-stripe) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L146) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [↑ Index · 目录](#user-content-examples)

## Wise · 转账报价复核

**Review a transfer quote**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/wise/UX.md)

**User journey · 用户旅程**　A sender reviewing a fictional quote wants to identify why a refresh changes the recipient amount.

**体验目标**　粗体并列两端金额，过期保留输入，更新费用后重新核对。

Both images show the result of **Refresh expired quote**. 两版在同一步截图，其他操作见下方试走路径。

Break out the fee before exchange. After refresh, show the recipient delta against the expired quote and retain the send amount.

**Base example · 基础示例**　`Refresh expired quote` → `€115.20`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wise-design.png)

**Same action · 同一步操作**　`Refresh expired quote` → `€115.20`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wise-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Wise · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png) | [![Wise · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Refresh expired quote</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Quote details**，按 Esc 返回，核对操作结果是否保留。

核对过期报价的算式，刷新后检查费用与到账额，再查看原报价。

`Show conversion math` → `Refresh expired quote` → `View expired quote`

**UX.md**　`Show conversion math` → `£97 × 1.20`　·　Undo / 返回　`Hide conversion`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L226)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-wise) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L163) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
