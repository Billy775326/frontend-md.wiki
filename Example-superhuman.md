[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Superhuman · 收件箱快速处理

**Process an inbox**

**给参与者的任务**　归档最后一封发票后列表空了。说明发票去了哪里，再把它放回原处。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A bookkeeper archives the last invoice and needs to know where it went before undoing.

**体验目标**　浅色阅读面保留当前邮件，快捷归档后即使列表为空也能撤销。

Both images show the result of **Archive**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/superhuman-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/superhuman/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L155)

[![Superhuman · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png)

**Visual reference · 视觉参考**　A violet introductory surface gives way to a quiet white reading area with restrained tabs.

## DESIGN.md + UX.md

Expose the archived message in All mail even when the current invoice list is empty. Undo must restore its unread place. 归档后可在全部邮件中找回原信，列表清空时也保留撤销入口。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/superhuman-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/superhuman/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L204)

[![Superhuman · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#superhuman`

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

## Review · 设计评审

Keep the active message readable while offering keyboard archive and an immediate undo near the count.

**Trade-off · 取舍**　Persistent action strips on every message interrupt scanning sender and subject.

**Check in your project · 项目验收**　Archive the last filtered message and undo from the empty state. Restore the original selection.

**Study prompt · 用户验证**　For support inboxes distinguish resolution from deletion. Ask where a colleague could still find the message.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/superhuman.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L293) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Storybook](https://github.com/Billy775326/frontend-md/wiki/Example-storybook) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Svelte →](https://github.com/Billy775326/frontend-md/wiki/Example-svelte)
