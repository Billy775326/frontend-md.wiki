[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Stripe · 事件投递排查

**Investigate webhook delivery**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/stripe-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/stripe/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L146)

[![Stripe · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design.png)

**Visual reference · 视觉参考**　Navy text and indigo actions provide technical contrast beneath an expressive gradient header.

## DESIGN.md + UX.md

Preview the failed endpoint separately from delivered targets. Mark queued delivery as pending until a response arrives and preserve the event ID. 只核对失败端点的重试范围，排队不能记作送达，成功的端点保持一次。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/stripe-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/stripe/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L206)

[![Stripe · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/stripe-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#stripe`

Choose a version and reset before each action. Open **Event payload** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Event payload**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Group attempts under one event identifier. Show response status and endpoint beside a scoped retry control.

靛色重试入口绑定具体端点，成功目标不重复投递。

**Trade-off · 取舍**　A retry at the event-list level can target the wrong destination.

**Check in your project · 项目验收**　Fail one of two endpoints and retry it. The successful endpoint receives no duplicate attempt.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/stripe.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L765) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

---

[← Square](https://github.com/Billy775326/frontend-md/wiki/Example-squareup) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Wise →](https://github.com/Billy775326/frontend-md/wiki/Example-wise)
