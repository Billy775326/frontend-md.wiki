[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# PayPal · 收款请求核对

**Check a payment request**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/paypal/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L733) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L91)

## DESIGN.md

**Visual reference · 视觉参考**　Bold black type on white makes a single amount prominent against occasional colored sections.

The main task comes first. **Request details** follows below. 主任务在上，相关资料在页面下方。

[![PayPal · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/paypal/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L127)

**UX.md**　`Verify requester` → `Evan Park · #91`　·　Undo / 返回　`Close verification`

Resolve equal amounts by requester and purpose. Show the selected request ID with the currency in the review step, including on phones. 同额请求在复核时把姓名、用途、请求号和币种一起展示，避免选错人。

[![PayPal · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/paypal-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#paypal`

`Request 92` → `Rina Patel`

Reset the UX version before trying the second image. **UX.md**　`Verify requester` → `Evan Park · #91`　·　Undo / 返回　`Close verification`

切换到第二版并重置，再按上面的操作复现右图。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep requester identity, currency and purpose adjacent to the amount. Separate declining from continuing.

大号金额紧邻币种和请求方，同额请求在窄屏也能区分。

**Trade-off · 取舍**　An oversize amount alone can hide a mistaken recipient.

**Check in your project · 项目验收**　Review two requests for the same amount. Their identities and references remain distinguishable at mobile width.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/paypal.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← NerdWallet](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Ramp →](https://github.com/Billy775326/frontend-md/wiki/Example-ramp)
