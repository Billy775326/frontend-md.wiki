**Superhuman · 收件箱快速处理**

**Process an inbox**　Expose the archived message in All mail even when the current invoice list is empty. Undo must restore its unread place. 归档后可在全部邮件中找回原信，列表清空时也保留撤销入口。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　归档最后一封发票后列表空了。说明发票去了哪里，再把它放回原处。

<a name="example-superhuman"></a>

**Same action · 同一步操作**　`Archive` → `No invoices left`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png" width="49%" align="top" alt="Superhuman · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png" width="49%" align="top" alt="Superhuman · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png" width="100%" align="top" alt="Superhuman · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png" width="100%" align="top" alt="Superhuman · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-superhuman)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Inbox · Invoices**
>
> Process the remaining message in the invoice queue.

**Base example · 基础示例**　`Archive` → `No invoices left`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
No invoices left
1 message archived
Undo archive
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/superhuman/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/superhuman-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L155)

**Visual reference · 视觉参考**　A violet introductory surface gives way to a quiet white reading area with restrained tabs.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅色阅读面保留当前邮件，快捷归档后即使列表为空也能撤销。

**Same action · 同一步操作**　`Archive` → `No invoices left`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Check All mail
No invoices left
1 message archived
Undo archive
Inbox empty · North Studio is still in All mail
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/superhuman/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/superhuman-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L204)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A bookkeeper archives the last invoice and needs to know where it went before undoing.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#superhuman`

Reset before each trial. Keep the steps within a trial together. Open **Message details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　归档最后一封账单，在全部邮件确认位置，撤销并检查发件人。

`Archive` → `Check All mail` → `Undo archive`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L128)

**Separate trial · 重置后另试**

**UX.md**　`Check All mail` → `All mail · North Studio`　·　Undo / 返回　`Back to invoices`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Back to invoices
All mail · North Studio
March invoice · 09:45Unread
Unread
09:45
March invoice
North Studio · Accounts
Your statement is ready for review.
Archive
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Queue decisions · 队列处理](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/queue.md)　Keep undo in the reading surface when archiving the final message. Changing mailbox should identify the original mailbox before restoring anything.

末封归档后仍可撤销，跨邮箱时标明恢复位置。

Keep the active message readable while offering keyboard archive and an immediate undo near the count.

**Trade-off · 取舍**　Persistent action strips on every message interrupt scanning sender and subject.

**Check in your project · 项目验收**　Archive the last filtered message and undo from the empty state. Restore the original selection.

**Study prompt · 用户验证**　For support inboxes distinguish resolution from deletion. Ask where a colleague could still find the message.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Storybook](https://github.com/Billy775326/frontend-md/wiki/Example-storybook) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-superhuman) · [Svelte →](https://github.com/Billy775326/frontend-md/wiki/Example-svelte)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/superhuman.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L293) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-superhuman)
