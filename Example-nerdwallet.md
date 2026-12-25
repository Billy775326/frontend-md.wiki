**NerdWallet · 费用方案比较**

**Compare cost scenarios**　Compare the difference using the same term for both plans. Include the multiplier so switching periods cannot hide a change of units. 两方案按同一周期算差额，同时列出月差额和月份乘数。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　按同样的使用假设，两档方案全年相差多少？请说明它和单月差额的关系。

<a name="example-nerdwallet"></a>

**Same action · 同一步操作**　`12 months` → `12-month totals`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png" width="49%" align="top" alt="NerdWallet · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png" width="49%" align="top" alt="NerdWallet · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design.png" width="100%" align="top" alt="NerdWallet · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nerdwallet-design-ux.png" width="100%" align="top" alt="NerdWallet · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nerdwallet)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nerdwallet/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nerdwallet-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L80)

**Visual reference · 视觉参考**　A green hierarchy and mint sections support a transition from explanation to comparison.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　薄荷色分区共享假设，调整周期后统一重算并展示明细。

**Same action · 同一步操作**　`12 months` → `12-month totals`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Plan A
144 per year in USD
Plan B
192 per year in USD
1 month
12 months
12-month totals
Plan A · $12 monthly
$144
Plan B · $16 monthly
$192
Calculate difference
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/nerdwallet/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nerdwallet-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L112)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A reader comparing sample plans needs to tell a monthly gap from a full-year difference.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nerdwallet`

Reset before each trial. Keep the steps within a trial together. Open **Assumptions** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Assumptions**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　展开月差额，切换十二个月，核对年差额后回到单月。

`Calculate difference` → `12 months` → `1 month`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L62)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Place the period control above all mint comparison groups. Split the results when an offer cannot be calculated over that term.

周期统一控制比较组，不支持该期限的方案单列。

Share one set of assumptions across options and expose the cost breakdown under each total.

**Trade-off · 取舍**　Separate calculators can silently compare different periods.

**Check in your project · 项目验收**　Change the period and verify all displayed totals use the same interval and units.

**Study prompt · 用户验证**　For utility estimates fix usage and period together. Ask the reader to calculate the annual difference independently.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Mercury](https://github.com/Billy775326/frontend-md/wiki/Example-mercury) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-nerdwallet) · [PayPal →](https://github.com/Billy775326/frontend-md/wiki/Example-paypal)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/nerdwallet.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L725) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-nerdwallet)
