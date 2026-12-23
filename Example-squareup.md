[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Square · 明细收据生成

**Issue an itemized receipt**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Receipt preview**
>
> Check quantities and the total before completing an order.

**Base example · 基础示例**　`Add one coffee` → `$11.00`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio Café
Item | Qty | Total
Coffee | 2 | $8
Bun | 1 | $3
Total · $11.00
Remove one coffee
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/squareup-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/squareup/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L131)

[![Square · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png)

**Visual reference · 视觉参考**　A display serif and geometric labels distinguish shop identity from line-item information.

## DESIGN.md + UX.md

Let the cashier check the print copy before handoff. Update line extensions, item count and total on each quantity change. 预览打印小票，修改咖啡数量后件数、小计和总额同步重算。

**UX.md**　`Print preview` → `2 items`　·　Undo / 返回　`Back to register`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Back to register
Studio Café
Coffee × 1   $4
Bun × 1      $3
───────────────
2 items   $7.00
Add one coffee
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/squareup-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/squareup/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L181)

[![Square · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#squareup`

Choose a version and reset before each action. Open **Order details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Order details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep quantity, adjustments and totals aligned. Offer print and digital delivery after preview.

衬线店名与明细分层，预览后选择打印或电子送达，数量修改同步更新。

**Trade-off · 取舍**　A separate receipt wizard repeats information already present in checkout.

**Check in your project · 项目验收**　Adjust a quantity and compare the preview with the printed fixture. Line totals match.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/squareup.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L757) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Revolut](https://github.com/Billy775326/frontend-md/wiki/Example-revolut) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Stripe →](https://github.com/Billy775326/frontend-md/wiki/Example-stripe)
