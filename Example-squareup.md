**Square · 明细收据生成**

**Issue an itemized receipt**　Let the cashier check the print copy before handoff. Update line extensions, item count and total on each quantity change. 预览打印小票，修改咖啡数量后件数、小计和总额同步重算。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　客人又加一杯咖啡。小票应有几件商品、几行明细、合计多少？

<a name="example-squareup"></a>

**Same action · 同一步操作**　`Add one coffee` → `$11.00`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png" width="49%" align="top" alt="Square · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png" width="49%" align="top" alt="Square · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design.png" width="100%" align="top" alt="Square · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/squareup-design-ux.png" width="100%" align="top" alt="Square · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-squareup)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/squareup/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/squareup-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L131)

**Visual reference · 视觉参考**　A display serif and geometric labels distinguish shop identity from line-item information.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　衬线店名与明细分层，预览后选择打印或电子送达，数量修改同步更新。

**Same action · 同一步操作**　`Add one coffee` → `$11.00`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
2 coffees
$8.00
1 bun
$3.00
Total
$11.00
Print preview
Studio Café
Item | Qty | Total
Coffee | 2 | $8
Bun | 1 | $3
Total · $11.00
Remove one coffee
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/squareup/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/squareup-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L181)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A cashier changing the quantity needs the receipt preview to match the current basket.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#squareup`

Reset before each trial. Keep the steps within a trial together. Open **Order details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Order details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先预览小票，加一杯咖啡，核对数量与金额，再减回。

`Print preview` → `Add one coffee` → `Remove extra coffee`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L98)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Let the receipt preview own delivery options beneath the serif shop name. Changing quantity invalidates the previous delivery preview.

收据预览内选送达方式，改数量后更新待发内容。

Keep quantity, adjustments and totals aligned. Offer print and digital delivery after preview.

**Trade-off · 取舍**　A separate receipt wizard repeats information already present in checkout.

**Check in your project · 项目验收**　Adjust a quantity and compare the preview with the printed fixture. Line totals match.

**Study prompt · 用户验证**　For a kitchen ticket distinguish line count and unit count. Ask for the number of physical items to prepare.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Revolut](https://github.com/Billy775326/frontend-md/wiki/Example-revolut) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-squareup) · [Stripe →](https://github.com/Billy775326/frontend-md/wiki/Example-stripe)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/squareup.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L757) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-squareup)
