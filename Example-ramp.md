**Ramp · 缺失凭据补交**

**Resolve missing receipts**　Filter the queue to failed files while retaining the affected expense. On successful retry replace the empty queue with an explicit completion state. 只处理失败的酒店凭证，重试成功时显示队列已清空，退出筛选核对火车票。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　火车票已上传，酒店凭据失败。再次处理后为什么失败列表空了？

<a name="example-ramp"></a>

**Same action · 同一步操作**　`Retry hotel` → `Hotel receipt attached`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png" width="49%" align="top" alt="Ramp · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png" width="49%" align="top" alt="Ramp · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png" width="100%" align="top" alt="Ramp · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png" width="100%" align="top" alt="Ramp · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ramp)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Missing receipts**
>
> Reconcile two travel expenses with the attached receipts.

**Base example · 基础示例**　`Retry hotel` → `Hotel receipt attached`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Expense | File | Status
Train · $18 | rail.pdf | Attached
Hotel · $84 | stay.pdf | Attached
Hotel receipt attached · Train unchanged
Replay upload
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ramp/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ramp-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L103)

**Visual reference · 视觉参考**　Neutral stone surfaces and one acid-lime action give a queue a clear next step.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

**Same action · 同一步操作**　`Retry hotel` → `Hotel receipt attached`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Failed receipts only
Expense | File | Status
Train · $18 | rail.pdf | Attached
Hotel · $84 | stay.pdf | Attached
Hotel receipt attached · Train unchanged
Replay upload
Hotel is attached. No other expense was resubmitted.
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/ramp/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ramp-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L148)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A traveler wants to retry one failed upload without touching receipts that already succeeded.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ramp`

Reset before each trial. Keep the steps within a trial together. Open **Trip report** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip report**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　筛选失败收据，重试酒店发票，查看空结果，再还原失败场景。

`Failed receipts only` → `Retry hotel` → `Replay upload`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L80)

**Separate trial · 重置后另试**

**UX.md**　`Failed receipts only` → `1 file needs attention`　·　Undo / 返回　`Show all expenses`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Show all expenses
1 file needs attention
Hotel · $84
stay.pdf · Failed
Retry hotel
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Retry boundary · 重试范围](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/retry.md)　Anchor attachment progress to the expense row. Before retrying a timed-out upload, check whether the receipt already exists for that expense.

费用行内显示进度，超时重传前先查凭据是否已存在。

Filter expenses missing evidence and attach a receipt to the selected charge. Show upload progress within that record.

**Trade-off · 取舍**　A single undifferentiated upload area risks attaching files to the wrong expense.

**Check in your project · 项目验收**　Start two uploads, fail one and retry it. Only the intended record changes.

**Study prompt · 用户验证**　In document intake preserve successful files. Ask why the list emptied and whether any receipts were deleted.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← PayPal](https://github.com/Billy775326/frontend-md/wiki/Example-paypal) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-ramp) · [Revolut →](https://github.com/Billy775326/frontend-md/wiki/Example-revolut)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/ramp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L741) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-ramp)
