**Wise · 转账报价复核**

**Review a transfer quote**　Break out the fee before exchange. After refresh, show the recipient delta against the expired quote and retain the send amount. 先扣费再换算，更新报价后对照旧值标出到账差额，汇出金额不变。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　原报价失效后收款额变了。请解释变动来自哪里，以及是否已经转出资金。

<a name="example-wise"></a>

**Same action · 同一步操作**　`Refresh expired quote` → `€115.20`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png" width="49%" align="top" alt="Wise · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png" width="49%" align="top" alt="Wise · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png" width="100%" align="top" alt="Wise · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png" width="100%" align="top" alt="Wise · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-wise)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Transfer quote**
>
> Compare the quoted destination amount before the transfer is confirmed.

**Base example · 基础示例**　`Refresh expired quote` → `€115.20`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
You send
£100.00
Recipient gets
€115.20
Fee £4
£1 = €1.20 · Sample rate
Terms changed · Review before continuing.
View expired quote
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/wise/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wise-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L163)

**Visual reference · 视觉参考**　Heavy display numbers and lime accents create a hierarchy for paired amounts.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　粗体并列两端金额，过期保留输入，更新费用后重新核对。

**Same action · 同一步操作**　`Refresh expired quote` → `€115.20`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Starting amount
£100
Updated fee
−£4
For conversion
£96
You send
£100.00
Recipient gets
€115.20
Fee £4
£1 = €1.20 · Sample rate
Terms changed · Review before continuing.
View expired quote
Show conversion math
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/wise/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wise-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L226)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A sender reviewing a fictional quote wants to identify why a refresh changes the recipient amount.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#wise`

Reset before each trial. Keep the steps within a trial together. Open **Quote details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Quote details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　核对过期报价的算式，刷新后检查费用与到账额，再查看原报价。

`Show conversion math` → `Refresh expired quote` → `View expired quote`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L116)

**Separate trial · 重置后另试**

**UX.md**　`Show conversion math` → `£97 × 1.20`　·　Undo / 返回　`Hide conversion`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
You send
£100.00
Recipient gets
€116.40
Fee £3
£1 = €1.20 · Sample rate
Refresh expired quote
Hide conversion
£97 × 1.20 = €116.40Expired · Reference only
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Keep quote expiry between the two bold amounts. Preserve the entered side while a replacement rate changes the other side and fee.

汇率过期保留原输入端，另端金额和费用重新复核。

Show sending and receiving amounts together with labeled fees and expiry. Require review of changed terms.

**Trade-off · 取舍**　A single large rate can obscure the net amount.

**Check in your project · 项目验收**　Expire a quote during review. Preserve the entered amount and display revised terms before proceeding.

**Study prompt · 用户验证**　For time-limited bookings keep the previously quoted total for comparison. Ask which input changed and whether anything was submitted.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Stripe](https://github.com/Billy775326/frontend-md/wiki/Example-stripe) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-wise)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/wise.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L773) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-wise)
