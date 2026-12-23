[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Fintech & Crypto · 金融与加密货币

<a name="examples"></a>

[Binance](#user-content-example-binance) · [Chase](#user-content-example-chase) · [Coinbase](#user-content-example-coinbase) · [Kraken](#user-content-example-kraken) · [Mastercard](#user-content-example-mastercard) · [Mercury](#user-content-example-mercury) · [NerdWallet](#user-content-example-nerdwallet) · [PayPal](#user-content-example-paypal) · [Ramp](#user-content-example-ramp) · [Revolut](#user-content-example-revolut) · [Square](#user-content-example-squareup) · [Stripe](#user-content-example-stripe) · [Wise](#user-content-example-wise)

<details>
<summary>All 13 walkthroughs · 按任务打开完整案例（13）</summary>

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

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-binance"></a>

## Binance · 行情自选观察

**Monitor a market watchlist**　·　`Pause updates` → `Delayed`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png" width="49%" align="top" alt="Binance · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png" width="49%" align="top" alt="Binance · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png" width="100%" align="top" alt="Binance · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png" width="100%" align="top" alt="Binance · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-binance)

</details>

Keep the watched instrument fixed. Compare quote timestamps directly so readers can distinguish a stale row from a market move. 固定关注标的，比较两行更新时间，暂停后用文字标出时间差。

<details>
<summary>Try both pages · 试一试　Pause updates</summary>

An observer needs to identify which of two simulated quotes is stale without losing the selected row.

黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Feed settings**，按 Esc 返回，核对操作结果是否保留。

暂停更新，对照两行时间，再恢复并核对延迟标志。

`Pause updates` → `Compare timestamps` → `Resume feed`

**UX.md**　`Compare timestamps` → `Quotes aligned`　·　Undo / 返回　`Hide timing`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L1)

[10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-binance) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/binance/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-chase"></a>

## Chase · 账户方案比较

**Compare account options**　·　`Everyday Plus` → `Plus selected`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png" width="49%" align="top" alt="Chase · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png" width="49%" align="top" alt="Chase · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png" width="100%" align="top" alt="Chase · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png" width="100%" align="top" alt="Chase · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-chase)

</details>

Compare the minimum requirement before opening an application. Retain the selected product and show its threshold again at review. 按当前账户类型核对最低余额门槛，切换产品时复核内容跟着更新。

<details>
<summary>Try both pages · 试一试　Everyday Plus</summary>

A visitor comparing fictional accounts wants to check the selected minimum before proceeding.

蓝色用于浏览，绿色申请入口跟随选择，提交前显示对应条件。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Account terms**，按 Esc 返回，核对操作结果是否保留。

查看基础账户门槛，切到 Plus，核对条件，再切回无需最低额的选项。

`Review account minimum` → `Everyday Plus` → `Everyday`

**UX.md**　`Review account minimum` → `Everyday · No minimum`　·　Undo / 返回　`Close requirements`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L16)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L12)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-chase) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/chase/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-coinbase"></a>

## Coinbase · 资产变动核对

**Review asset activity**　·　`Complete transfer` → `Settled balance · 8`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png" width="49%" align="top" alt="Coinbase · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png" width="49%" align="top" alt="Coinbase · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png" width="100%" align="top" alt="Coinbase · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png" width="100%" align="top" alt="Coinbase · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-coinbase)

</details>

Reconcile the balance by transaction ID. Move the transfer from pending to settled only once and show the arithmetic on the receipt. 打开同一流水凭据，待入账金额单列，完成后核对余额只增加一次。

<details>
<summary>Try both pages · 试一试　Complete transfer</summary>

A wallet owner wants to reconcile a pending transfer with the settled balance exactly once.

白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Wallet details**，按 Esc 返回，核对操作结果是否保留。

先看待处理凭据，完成转账模拟，核对同一编号和余额，再重放。

`View TR-907 receipt` → `Complete transfer` → `Replay pending status`

**UX.md**　`View TR-907 receipt` → `Pending · 3 AUR`　·　Undo / 返回　`Close receipt`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L27)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L35)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/coinbase/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-kraken"></a>

## Kraken · 阈值提醒设置

**Set a threshold alert**　·　`Below` → `falls below`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png" width="49%" align="top" alt="Kraken · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png" width="49%" align="top" alt="Kraken · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png" width="100%" align="top" alt="Kraken · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png" width="100%" align="top" alt="Kraken · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-kraken)

</details>

Test the direction with prices on either side of the threshold and at equality. Keep the test separate from enabling notifications. 用低于、等于和高于阈值的三个样本验证方向，测试不会启用通知。

<details>
<summary>Try both pages · 试一试　Below</summary>

A user drafting a simulated price alert needs to understand strict inequality at the threshold.

紫色突出当前条件，保存前用完整语句复核方向和阈值。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Alert details**，按 Esc 返回，核对操作结果是否保留。

切成低于条件，测试临界值，再切成高于，核对等于阈值时的结果。

`Below` → `Test threshold` → `Above`

**UX.md**　`Test threshold` → `$100 · No alert`　·　Undo / 返回　`Close test`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L42)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L54)

[05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-kraken) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/kraken/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mastercard"></a>

## Mastercard · 卡片权益查询

**Find a card benefit**　·　`Region B` → `Unavailable in Region B`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png" width="49%" align="top" alt="Mastercard · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png" width="49%" align="top" alt="Mastercard · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png" width="100%" align="top" alt="Mastercard · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png" width="100%" align="top" alt="Mastercard · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mastercard)

</details>

Compare regional restrictions against one fixed card. Show expiry with the eligible region and exclusion with the other region. 固定卡种对照两地权益，将有效期和排除条件分别绑定到地区。

<details>
<summary>Try both pages · 试一试　Region B</summary>

A traveler wants to check whether the same sample benefit applies in a different region.

暖色分区突出权益，地区与卡种联动，适用条件和期限就近展示。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip details**，按 Esc 返回，核对操作结果是否保留。

切换到 B 区，查看地区差别，回到 A 区确认适用条件。

`Region B` → `Compare regions` → `Region A`

**UX.md**　`Compare regions` → `B · Excluded`　·　Undo / 返回　`Hide regions`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L53)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L74)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mastercard/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mercury"></a>

## Mercury · 待处理发票审核

**Review incoming invoices**　·　`Correct reference` → `Reference matched`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png" width="49%" align="top" alt="Mercury · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png" width="49%" align="top" alt="Mercury · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png" width="100%" align="top" alt="Mercury · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png" width="100%" align="top" alt="Mercury · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mercury)

</details>

Isolate the ambiguous first glyph at document scale. Refresh only the extracted character after correction, preserving the original scan. 把原件与识别值容易混淆的首字符放大核对，更正只影响识别侧。

<details>
<summary>Try both pages · 试一试　Correct reference</summary>

A bookkeeper comparing an OCR result to an invoice needs to fix just the first character.

浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Invoice notes**，按 Esc 返回，核对操作结果是否保留。

放大首字符，更正编号，再撤销并核对扫描件保持原样。

`Magnify first character` → `Correct reference` → `Undo correction`

**UX.md**　`Magnify first character` → `Scan · B`　·　Undo / 返回　`Fit reference`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L67)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L97)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-mercury) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mercury/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-nerdwallet"></a>

## NerdWallet · 费用方案比较

**Compare cost scenarios**　·　`12 months` → `12-month totals`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png" width="49%" align="top" alt="NerdWallet · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png" width="49%" align="top" alt="NerdWallet · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png" width="100%" align="top" alt="NerdWallet · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png" width="100%" align="top" alt="NerdWallet · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nerdwallet)

</details>

Compare the difference using the same term for both plans. Include the multiplier so switching periods cannot hide a change of units. 两方案按同一周期算差额，同时列出月差额和月份乘数。

<details>
<summary>Try both pages · 试一试　12 months</summary>

A reader comparing sample plans needs to tell a monthly gap from a full-year difference.

薄荷色分区共享假设，调整周期后统一重算并展示明细。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Assumptions**，按 Esc 返回，核对操作结果是否保留。

展开月差额，切换十二个月，核对年差额后回到单月。

`Calculate difference` → `12 months` → `1 month`

**UX.md**　`Calculate difference` → `1 × $4 = $4`　·　Undo / 返回　`Hide calculation`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L80)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L112)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/nerdwallet/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-paypal"></a>

## PayPal · 收款请求核对

**Check a payment request**　·　`Request 92` → `Rina Patel`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png" width="49%" align="top" alt="PayPal · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png" width="49%" align="top" alt="PayPal · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png" width="100%" align="top" alt="PayPal · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png" width="100%" align="top" alt="PayPal · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-paypal)

</details>

Resolve equal amounts by requester and purpose. Show the selected request ID with the currency in the review step, including on phones. 同额请求在复核时把姓名、用途、请求号和币种一起展示，避免选错人。

<details>
<summary>Try both pages · 试一试　Request 92</summary>

A recipient has two equal requests and must find the one for train tickets by requester and ID.

大号金额紧邻币种和请求方，同额请求在窄屏也能区分。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

先核对 91 的请求人，切到 92 找出车票，再回到原请求。

`Verify requester` → `Request 92` → `Request 91`

**UX.md**　`Verify requester` → `Evan Park · #91`　·　Undo / 返回　`Close verification`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L91)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L127)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-paypal) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/paypal/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-ramp"></a>

## Ramp · 缺失凭据补交

**Resolve missing receipts**　·　`Retry hotel` → `Hotel receipt attached`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png" width="49%" align="top" alt="Ramp · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png" width="49%" align="top" alt="Ramp · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png" width="100%" align="top" alt="Ramp · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png" width="100%" align="top" alt="Ramp · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ramp)

</details>

Filter the queue to failed files while retaining the affected expense. On successful retry replace the empty queue with an explicit completion state. 只处理失败的酒店凭证，重试成功时显示队列已清空，退出筛选核对火车票。

<details>
<summary>Try both pages · 试一试　Retry hotel</summary>

A traveler wants to retry one failed upload without touching receipts that already succeeded.

亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip report**，按 Esc 返回，核对操作结果是否保留。

筛选失败收据，重试酒店发票，查看空结果，再还原失败场景。

`Failed receipts only` → `Retry hotel` → `Replay upload`

**UX.md**　`Failed receipts only` → `1 file needs attention`　·　Undo / 返回　`Show all expenses`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L103)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L148)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-ramp) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/ramp/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-revolut"></a>

## Revolut · 多账户余额切换

**Switch account balances**　·　`Travel · EUR` → `€820.00`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png" width="49%" align="top" alt="Revolut · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png" width="49%" align="top" alt="Revolut · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png" width="100%" align="top" alt="Revolut · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png" width="100%" align="top" alt="Revolut · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-revolut)

</details>

Offer a discreet balance view while retaining account and currency labels. Keep amounts masked during account changes and restore the active ledger only. 在公共场合隐藏余额和流水金额，切换账户时继续隐藏，恢复后显示当前币种。

<details>
<summary>Try both pages · 试一试　Travel · EUR</summary>

A traveler sharing a screen needs to switch accounts without disclosing balances or line amounts.

彩色账户选择器配名称和币种，快速切换时余额与流水保持同一归属。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Wallet notes**，按 Esc 返回，核对操作结果是否保留。

隐藏金额，切换欧元旅行账户，回到英镑账户再显示金额。

`Hide amounts` → `Travel · EUR` → `Daily · GBP` → `Reveal amounts`

**UX.md**　`Hide amounts` → `••••`　·　Undo / 返回　`Reveal amounts`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L117)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L171)

[14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-revolut) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/revolut/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-squareup"></a>

## Square · 明细收据生成

**Issue an itemized receipt**　·　`Add one coffee` → `$11.00`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png" width="49%" align="top" alt="Square · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png" width="49%" align="top" alt="Square · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png" width="100%" align="top" alt="Square · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png" width="100%" align="top" alt="Square · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-squareup)

</details>

Let the cashier check the print copy before handoff. Update line extensions, item count and total on each quantity change. 预览打印小票，修改咖啡数量后件数、小计和总额同步重算。

<details>
<summary>Try both pages · 试一试　Add one coffee</summary>

A cashier changing the quantity needs the receipt preview to match the current basket.

衬线店名与明细分层，预览后选择打印或电子送达，数量修改同步更新。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Order details**，按 Esc 返回，核对操作结果是否保留。

先预览小票，加一杯咖啡，核对数量与金额，再减回。

`Print preview` → `Add one coffee` → `Remove extra coffee`

**UX.md**　`Print preview` → `2 items`　·　Undo / 返回　`Back to register`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L131)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L181)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-squareup) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/squareup/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-stripe"></a>

## Stripe · 事件投递排查

**Investigate webhook delivery**　·　`Retry /billing` → `Billing retry queued`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png" width="49%" align="top" alt="Stripe · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png" width="49%" align="top" alt="Stripe · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png" width="100%" align="top" alt="Stripe · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png" width="100%" align="top" alt="Stripe · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-stripe)

</details>

Preview the failed endpoint separately from delivered targets. Mark queued delivery as pending until a response arrives and preserve the event ID. 只核对失败端点的重试范围，排队不能记作送达，成功的端点保持一次。

<details>
<summary>Try both pages · 试一试　Retry /billing</summary>

An integrator needs to retry a single failed webhook without redelivering an accepted endpoint.

靛色重试入口绑定具体端点，成功目标不重复投递。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Event payload**，按 Esc 返回，核对操作结果是否保留。

核对重发范围，只重试账单端点，检查订单端点次数，再重放。

`Review retry scope` → `Retry /billing` → `Replay failure`

**UX.md**　`Review retry scope` → `Excluded · /orders`　·　Undo / 返回　`Close scope`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L146)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L206)

[09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-stripe) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/stripe/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-wise"></a>

## Wise · 转账报价复核

**Review a transfer quote**　·　`Refresh expired quote` → `€115.20`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png" width="49%" align="top" alt="Wise · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png" width="49%" align="top" alt="Wise · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png" width="100%" align="top" alt="Wise · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png" width="100%" align="top" alt="Wise · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-wise)

</details>

Break out the fee before exchange. After refresh, show the recipient delta against the expired quote and retain the send amount. 先扣费再换算，更新报价后对照旧值标出到账差额，汇出金额不变。

<details>
<summary>Try both pages · 试一试　Refresh expired quote</summary>

A sender reviewing a fictional quote wants to identify why a refresh changes the recipient amount.

粗体并列两端金额，过期保留输入，更新费用后重新核对。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Quote details**，按 Esc 返回，核对操作结果是否保留。

核对过期报价的算式，刷新后检查费用与到账额，再查看原报价。

`Show conversion math` → `Refresh expired quote` → `View expired quote`

**UX.md**　`Show conversion math` → `£97 × 1.20`　·　Undo / 返回　`Hide conversion`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L163)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L226)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-wise) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/wise/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
