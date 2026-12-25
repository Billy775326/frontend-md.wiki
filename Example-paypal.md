**PayPal · 收款请求核对**

**Check a payment request**　Resolve equal amounts by requester and purpose. Show the selected request ID with the currency in the review step, including on phones. 同额请求在复核时把姓名、用途、请求号和币种一起展示，避免选错人。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　两个请求金额相同。找出那笔车票请求，核对请求人和编号，先不付款。

<a name="example-paypal"></a>

**Same action · 同一步操作**　`Request 92` → `Rina Patel`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png" width="49%" align="top" alt="PayPal · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png" width="49%" align="top" alt="PayPal · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png" width="100%" align="top" alt="PayPal · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png" width="100%" align="top" alt="PayPal · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-paypal)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Requests for $48**
>
> Identify a payment request by sender and reference number.

**Base example · 基础示例**　`Request 92` → `Rina Patel`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Request 91
Request 92
Requested by
Rina Patel
48.00 USD
#92 · Train tickets
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/paypal/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/paypal-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L91)

**Visual reference · 视觉参考**　Bold black type on white makes a single amount prominent against occasional colored sections.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　大号金额紧邻币种和请求方，同额请求在窄屏也能区分。

**Same action · 同一步操作**　`Request 92` → `Rina Patel`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Request 92
Rina Patel
Train tickets
Verify requester
Request 91
Request 92
Requested by
Rina Patel
48.00 USD
#92 · Train tickets
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/paypal/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/paypal-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L127)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A recipient has two equal requests and must find the one for train tickets by requester and ID.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#paypal`

Reset before each trial. Keep the steps within a trial together. Open **Request details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先核对 91 的请求人，切到 92 找出车票，再回到原请求。

`Verify requester` → `Request 92` → `Request 91`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L71)

**Separate trial · 重置后另试**

**UX.md**　`Verify requester` → `Evan Park · #91`　·　Undo / 返回　`Close verification`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close verification
Request 91
Request 92
Evan Park · #91
48.00 USD
Studio supplies
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Keep sender and currency against the large amount at phone width. When two requests match, reveal the request ID before any decision.

窄屏金额旁保留请求方和币种，同额同人再核对请求号。

Keep requester identity, currency and purpose adjacent to the amount. Separate declining from continuing.

**Trade-off · 取舍**　An oversize amount alone can hide a mistaken recipient.

**Check in your project · 项目验收**　Review two requests for the same amount. Their identities and references remain distinguishable at mobile width.

**Study prompt · 用户验证**　In shared expenses expose purpose alongside amount. Ask for the request number and record any reliance on amount alone.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← NerdWallet](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-paypal) · [Ramp →](https://github.com/Billy775326/frontend-md/wiki/Example-ramp)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/paypal.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L733) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-paypal)
