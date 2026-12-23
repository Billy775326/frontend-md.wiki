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

Both pages use the same visual reference and fictional records. The second image shows the result of the named action. Select an image for its full size.

左图为基础页面，右图展示触发专属交互后的状态。点图查看原图，进入 UX.md 查阅设计依据、异常处理和验收条件。

## Binance · 行情自选观察

**Monitor a market watchlist**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/binance/UX.md)

黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

Keep the watched instrument fixed. Compare quote timestamps directly so readers can distinguish a stale row from a market move.

**Base example · 基础示例**　`Pause updates` → `Delayed`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/binance-design.png)

**UX.md**　`Compare timestamps` → `Quotes aligned`　·　Undo / 返回　`Hide timing`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/binance-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Binance · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png) | [![Binance · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Pause updates</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Feed settings**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-binance) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L1) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

## Chase · 账户方案比较

**Compare account options**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/chase/UX.md)

蓝色用于浏览，绿色申请入口跟随选择，提交前显示对应条件。

Compare the minimum requirement before opening an application. Retain the selected product and show its threshold again at review.

**Base example · 基础示例**　`Everyday Plus` → `Plus selected`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/chase-design.png)

**UX.md**　`Review account minimum` → `Everyday · No minimum`　·　Undo / 返回　`Close requirements`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/chase-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Chase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png) | [![Chase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Everyday Plus</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Account terms**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L12)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-chase) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L16) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Coinbase · 资产变动核对

**Review asset activity**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/coinbase/UX.md)

白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

Reconcile the balance by transaction ID. Move the transfer from pending to settled only once and show the arithmetic on the receipt.

**Base example · 基础示例**　`Complete transfer` → `Settled balance · 8`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/coinbase-design.png)

**UX.md**　`View TR-907 receipt` → `Pending · 3 AUR`　·　Undo / 返回　`Close receipt`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/coinbase-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Coinbase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png) | [![Coinbase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Complete transfer</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Wallet details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L35)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L27) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Kraken · 阈值提醒设置

**Set a threshold alert**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/kraken/UX.md)

紫色突出当前条件，保存前用完整语句复核方向和阈值。

Test the direction with prices on either side of the threshold and at equality. Keep the test separate from enabling notifications.

**Base example · 基础示例**　`Below` → `falls below`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/kraken-design.png)

**UX.md**　`Test threshold` → `$100 · No alert`　·　Undo / 返回　`Close test`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/kraken-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Kraken · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png) | [![Kraken · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Below</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Alert details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L54)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-kraken) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L42) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts) · [↑ Index · 目录](#user-content-examples)

## Mastercard · 卡片权益查询

**Find a card benefit**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mastercard/UX.md)

暖色分区突出权益，地区与卡种联动，适用条件和期限就近展示。

Compare regional restrictions against one fixed card. Show expiry with the eligible region and exclusion with the other region.

**Base example · 基础示例**　`Region B` → `Unavailable in Region B`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mastercard-design.png)

**UX.md**　`Compare regions` → `B · Excluded`　·　Undo / 返回　`Hide regions`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mastercard-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Mastercard · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png) | [![Mastercard · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Region B</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Trip details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L74)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L53) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Mercury · 待处理发票审核

**Review incoming invoices**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mercury/UX.md)

浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

Isolate the ambiguous first glyph at document scale. Refresh only the extracted character after correction, preserving the original scan.

**Base example · 基础示例**　`Correct reference` → `Reference matched`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mercury-design.png)

**UX.md**　`Magnify first character` → `Scan · B`　·　Undo / 返回　`Fit reference`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mercury-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Mercury · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png) | [![Mercury · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Correct reference</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Invoice notes**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L97)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mercury) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L67) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## NerdWallet · 费用方案比较

**Compare cost scenarios**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/nerdwallet/UX.md)

薄荷色分区共享假设，调整周期后统一重算并展示明细。

Compare the difference using the same term for both plans. Include the multiplier so switching periods cannot hide a change of units.

**Base example · 基础示例**　`12 months` → `12-month totals`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nerdwallet-design.png)

**UX.md**　`Calculate difference` → `1 × $4 = $4`　·　Undo / 返回　`Hide calculation`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nerdwallet-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![NerdWallet · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png) | [![NerdWallet · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png) |

<details>
<summary>Try both pages · 试一试　12 months</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Assumptions**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L112)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L80) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## PayPal · 收款请求核对

**Check a payment request**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/paypal/UX.md)

大号金额紧邻币种和请求方，同额请求在窄屏也能区分。

Resolve equal amounts by requester and purpose. Show the selected request ID with the currency in the review step, including on phones.

**Base example · 基础示例**　`Request 92` → `Rina Patel`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/paypal-design.png)

**UX.md**　`Verify requester` → `Evan Park · #91`　·　Undo / 返回　`Close verification`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/paypal-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![PayPal · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png) | [![PayPal · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Request 92</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L127)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-paypal) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L91) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Ramp · 缺失凭据补交

**Resolve missing receipts**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/ramp/UX.md)

亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

Filter the queue to failed files while retaining the affected expense. On successful retry replace the empty queue with an explicit completion state.

**Base example · 基础示例**　`Retry hotel` → `Hotel receipt attached`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ramp-design.png)

**UX.md**　`Failed receipts only` → `1 file needs attention`　·　Undo / 返回　`Show all expenses`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ramp-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Ramp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png) | [![Ramp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Retry hotel</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Trip report**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L148)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ramp) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L103) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Revolut · 多账户余额切换

**Switch account balances**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/revolut/UX.md)

彩色账户选择器配名称和币种，快速切换时余额与流水保持同一归属。

Offer a discreet balance view while retaining account and currency labels. Keep amounts masked during account changes and restore the active ledger only.

**Base example · 基础示例**　`Travel · EUR` → `€820.00`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/revolut-design.png)

**UX.md**　`Hide amounts` → `••••`　·　Undo / 返回　`Reveal amounts`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/revolut-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Revolut · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png) | [![Revolut · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Travel · EUR</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Wallet notes**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L171)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-revolut) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L117) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

## Square · 明细收据生成

**Issue an itemized receipt**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/squareup/UX.md)

衬线店名与明细分层，预览后选择打印或电子送达，数量修改同步更新。

Let the cashier check the print copy before handoff. Update line extensions, item count and total on each quantity change.

**Base example · 基础示例**　`Add one coffee` → `$11.00`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/squareup-design.png)

**UX.md**　`Print preview` → `2 items`　·　Undo / 返回　`Back to register`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/squareup-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Square · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png) | [![Square · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Add one coffee</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Order details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L181)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-squareup) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L131) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Stripe · 事件投递排查

**Investigate webhook delivery**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/stripe/UX.md)

靛色重试入口绑定具体端点，成功目标不重复投递。

Preview the failed endpoint separately from delivered targets. Mark queued delivery as pending until a response arrives and preserve the event ID.

**Base example · 基础示例**　`Retry /billing` → `Billing retry queued`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/stripe-design.png)

**UX.md**　`Review retry scope` → `Excluded · /orders`　·　Undo / 返回　`Close scope`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/stripe-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Stripe · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png) | [![Stripe · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Retry /billing</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Event payload**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L206)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-stripe) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L146) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [↑ Index · 目录](#user-content-examples)

## Wise · 转账报价复核

**Review a transfer quote**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/wise/UX.md)

粗体并列两端金额，过期保留输入，更新费用后重新核对。

Break out the fee before exchange. After refresh, show the recipient delta against the expired quote and retain the send amount.

**Base example · 基础示例**　`Refresh expired quote` → `€115.20`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wise-design.png)

**UX.md**　`Show conversion math` → `£97 × 1.20`　·　Undo / 返回　`Hide conversion`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wise-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Wise · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png) | [![Wise · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Refresh expired quote</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Quote details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L226)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-wise) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L163) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
