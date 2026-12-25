**Kraken · 阈值提醒设置**

**Set a threshold alert**　Test the direction with prices on either side of the threshold and at equality. Keep the test separate from enabling notifications. 用低于、等于和高于阈值的三个样本验证方向，测试不会启用通知。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　只想在价格严格跌破阈值时收到提醒。刚好等于阈值会怎样？

<a name="example-kraken"></a>

**Same action · 同一步操作**　`Below` → `falls below`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png" width="49%" align="top" alt="Kraken · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png" width="49%" align="top" alt="Kraken · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design.png" width="100%" align="top" alt="Kraken · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/kraken-design-ux.png" width="100%" align="top" alt="Kraken · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-kraken)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Price alert**
>
> Set a direction for an alert on a fictional currency pair.

**Base example · 基础示例**　`Below` → `falls below`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Demo pair · AUR / USD
100 USD
Above
Below
Notify me when AUR falls below $100.
Rule preview · No notification sent
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/kraken/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/kraken-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L42)

**Visual reference · 视觉参考**　Purple emphasis on white gives the active rule a clear focal point.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　紫色突出当前条件，保存前用完整语句复核方向和阈值。

**Same action · 同一步操作**　`Below` → `falls below`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Demo pair · AUR / USD
100 USD
Above
Below
Notify me when AUR falls below $100.
Rule preview · No notification sent
Test threshold
Try a sample value
$99
$100
Below 100 · would trigger
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/kraken/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/kraken-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L54)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A user drafting a simulated price alert needs to understand strict inequality at the threshold.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#kraken`

Reset before each trial. Keep the steps within a trial together. Open **Alert details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Alert details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切成低于条件，测试临界值，再切成高于，核对等于阈值时的结果。

`Below` → `Test threshold` → `Above`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L32)

**Separate trial · 重置后另试**

**UX.md**　`Test threshold` → `$100 · No alert`　·　Undo / 返回　`Close test`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Demo pair · AUR / USD
100 USD
Above
Below
Notify me when AUR rises above $100.
Rule preview · No notification sent
Close test
$99 · No alert
$100 · No alert
$101 · Alert
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Put a readable threshold sentence beneath the purple direction selector. Recompute its wording after a unit change before enabling save.

阈值方向写成完整语句，换单位后再核对。

Group instrument, direction and threshold into a readable condition. Preview the alert sentence before saving.

**Trade-off · 取舍**　An isolated numeric input leaves the comparison direction ambiguous.

**Check in your project · 项目验收**　Change above to below and verify the preview and saved rule match.

**Study prompt · 用户验证**　For inventory alarms state equality explicitly. Ask whether exactly 100 triggers either rule and watch for direction mistakes.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Coinbase](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-kraken) · [Mastercard →](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/kraken.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L701) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

[↑ Compare · 返回对照图](#user-content-example-kraken)
