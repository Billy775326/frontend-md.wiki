[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# NerdWallet · 费用方案比较

**Compare cost scenarios**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Compare plan costs**
>
> Compare the recurring cost of two plans over the same period.

**Base example · 基础示例**　`12 months` → `12-month totals`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
1 month
12 months
12-month totals
Plan A · $12 monthly
$144
Plan B · $16 monthly
$192
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nerdwallet-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nerdwallet/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L80)

[![NerdWallet · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png)

**Visual reference · 视觉参考**　A green hierarchy and mint sections support a transition from explanation to comparison.

## DESIGN.md + UX.md

Compare the difference using the same term for both plans. Include the multiplier so switching periods cannot hide a change of units. 两方案按同一周期算差额，同时列出月差额和月份乘数。

**UX.md**　`Calculate difference` → `1 × $4 = $4`　·　Undo / 返回　`Hide calculation`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
1 month
12 months
Monthly totals
Plan A · $12 monthly
$12
Plan B · $16 monthly
$16
Hide calculation
1 × $4 = $4
Plan B minus plan A · USD
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nerdwallet-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/nerdwallet/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L112)

[![NerdWallet · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nerdwallet`

Choose a version and reset before each action. Open **Assumptions** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Assumptions**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Share one set of assumptions across options and expose the cost breakdown under each total.

薄荷色分区共享假设，调整周期后统一重算并展示明细。

**Trade-off · 取舍**　Separate calculators can silently compare different periods.

**Check in your project · 项目验收**　Change the period and verify all displayed totals use the same interval and units.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/nerdwallet.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L725) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Mercury](https://github.com/Billy775326/frontend-md/wiki/Example-mercury) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [PayPal →](https://github.com/Billy775326/frontend-md/wiki/Example-paypal)
