[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Wise · 转账报价复核

**Review a transfer quote**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/wise/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L773) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L163)

## DESIGN.md

**Visual reference · 视觉参考**　Heavy display numbers and lime accents create a hierarchy for paired amounts.

The main task comes first. **Quote details** follows below. 主任务在上，相关资料在页面下方。

[![Wise · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/wise/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L226)

**UX.md**　`Show conversion math` → `£97 × 1.20`　·　Undo / 返回　`Hide conversion`

Break out the fee before exchange. After refresh, show the recipient delta against the expired quote and retain the send amount. 先扣费再换算，更新报价后对照旧值标出到账差额，汇出金额不变。

[![Wise · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wise-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#wise`

`Refresh expired quote` → `€115.20`

Reset the UX version before trying the second image. **UX.md**　`Show conversion math` → `£97 × 1.20`　·　Undo / 返回　`Hide conversion`

切换到第二版并重置，再按上面的操作复现右图。打开 **Quote details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show sending and receiving amounts together with labeled fees and expiry. Require review of changed terms.

粗体并列两端金额，过期保留输入，更新费用后重新核对。

**Trade-off · 取舍**　A single large rate can obscure the net amount.

**Check in your project · 项目验收**　Expire a quote during review. Preserve the entered amount and display revised terms before proceeding.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/wise.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Stripe](https://github.com/Billy775326/frontend-md/wiki/Example-stripe) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)
