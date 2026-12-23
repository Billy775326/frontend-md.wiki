[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Ramp · 缺失凭据补交

**Resolve missing receipts**

**给参与者的任务**　火车票已上传，酒店凭据失败。再次处理后为什么失败列表空了？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A traveler wants to retry one failed upload without touching receipts that already succeeded.

**体验目标**　亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

Both images show the result of **Retry hotel**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ramp-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ramp/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L103)

[![Ramp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png)

**Visual reference · 视觉参考**　Neutral stone surfaces and one acid-lime action give a queue a clear next step.

## DESIGN.md + UX.md

Filter the queue to failed files while retaining the affected expense. On successful retry replace the empty queue with an explicit completion state. 只处理失败的酒店凭证，重试成功时显示队列已清空，退出筛选核对火车票。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ramp-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/ramp/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L148)

[![Ramp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ramp`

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

## Review · 设计评审

Filter expenses missing evidence and attach a receipt to the selected charge. Show upload progress within that record.

**Trade-off · 取舍**　A single undifferentiated upload area risks attaching files to the wrong expense.

**Check in your project · 项目验收**　Start two uploads, fail one and retry it. Only the intended record changes.

**Study prompt · 用户验证**　In document intake preserve successful files. Ask why the list emptied and whether any receipts were deleted.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/ramp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L741) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← PayPal](https://github.com/Billy775326/frontend-md/wiki/Example-paypal) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Revolut →](https://github.com/Billy775326/frontend-md/wiki/Example-revolut)
