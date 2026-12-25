**Stripe · 事件投递排查**

**Investigate webhook delivery**　Preview the failed endpoint separately from delivered targets. Mark queued delivery as pending until a response arrives and preserve the event ID. 只核对失败端点的重试范围，排队不能记作送达，成功的端点保持一次。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　一个事件发往两个端点。只补发失败的那一路，说明各路目前的状态和次数。

<a name="example-stripe"></a>

**Same action · 同一步操作**　`Retry /billing` → `Billing retry queued`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png" width="49%" align="top" alt="Stripe · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png" width="49%" align="top" alt="Stripe · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png" width="100%" align="top" alt="Stripe · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png" width="100%" align="top" alt="Stripe · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-stripe)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Webhook delivery**
>
> Inspect delivery attempts for a single invoice event.

**Base example · 基础示例**　`Retry /billing` → `Billing retry queued`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
evt_demo_412
invoice.created
Endpoint | Result | Attempts
/orders | 200 OK | 1
/billing | Queued | 2
Billing retry queued · /orders remains at one attempt.
Replay failure
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/stripe/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/stripe-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L146)

**Visual reference · 视觉参考**　Navy text and indigo actions provide technical contrast beneath an expressive gradient header.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　靛色重试入口绑定具体端点，成功目标不重复投递。

**Same action · 同一步操作**　`Retry /billing` → `Billing retry queued`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
evt_demo_412
invoice.created
Endpoint | Result | Attempts
/orders | 200 OK | 1
/billing | Queued | 2
evt_demo_412
/billing
Attempt 2 queued
Billing retry queued · /orders remains at one attempt.
Replay failure
Review retry scope
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/stripe/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/stripe-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L206)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An integrator needs to retry a single failed webhook without redelivering an accepted endpoint.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#stripe`

Reset before each trial. Keep the steps within a trial together. Open **Event payload** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Event payload**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　核对重发范围，只重试账单端点，检查订单端点次数，再重放。

`Review retry scope` → `Retry /billing` → `Replay failure`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L107)

**Separate trial · 重置后另试**

**UX.md**　`Review retry scope` → `Excluded · /orders`　·　Undo / 返回　`Close scope`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
evt_demo_412
invoice.created
Endpoint | Result | Attempts
/orders | 200 OK | 1
/billing | 503 | 1
Retry /billing
Close scope
Excluded · /orders
/billing · Retry eligible
evt_demo_412
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Retry boundary · 重试范围](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/retry.md)　Scope the indigo retry to an endpoint and event ID. Unknown delivery needs reconciliation before a second send, even after bulk filtering.

端点与事件共同限定重试，结果不明先核对投递记录。

Group attempts under one event identifier. Show response status and endpoint beside a scoped retry control.

**Trade-off · 取舍**　A retry at the event-list level can target the wrong destination.

**Check in your project · 项目验收**　Fail one of two endpoints and retry it. The successful endpoint receives no duplicate attempt.

**Study prompt · 用户验证**　For fan-out events distinguish queue acceptance from endpoint acknowledgment. Count duplicate deliveries by event and destination.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Square](https://github.com/Billy775326/frontend-md/wiki/Example-squareup) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-stripe) · [Wise →](https://github.com/Billy775326/frontend-md/wiki/Example-wise)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/stripe.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L765) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

[↑ Compare · 返回对照图](#user-content-example-stripe)
