[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Intercom · 客服会话转接

**Hand a case to support**

**给参与者的任务**　先写一段内部交接信息和一段给客户的回复。放弃交接后，哪些内容可能让客户看到？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A support agent reconsidering a handoff must keep the private summary separate from the customer reply.

**体验目标**　暖白对话区旁预览接收方与转交摘要，取消时分别保留内外草稿。

Both images show the result of **Cancel transfer**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Case #418 · Delivery**
>
> Check the customer’s question before handing off the conversation.

**Base example · 基础示例**　`Cancel transfer` → `Transfer canceled`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Customer · 11:28
Has my parcel left yet?
Unsent reply · I will check with dispatch.
Dispatch team
Internal summary · Check tracking scan #114
Transfer canceled · Drafts retained
Review transfer
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/intercom/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L65)

[![Intercom · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png)

**Visual reference · 视觉参考**　Soft cream, charcoal text and vivid orange give the main decision clear priority.

## DESIGN.md + UX.md

Isolate the customer view from the internal handoff. Render only the current unsent customer reply and restore both drafts on return. 切到客户可见预览时只显示对外回复，内部联系摘要留在原处，返回后分别恢复。

**Same action · 同一步操作**　`Cancel transfer` → `Transfer canceled`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Handoff
Canceled
Customer reply
Unsent
Customer · 11:28
Has my parcel left yet?
Unsent reply · I will check with dispatch.
Dispatch team
Internal summary · Check tracking scan #114
Transfer canceled · Drafts retained
Review transfer
Preview customer message
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/intercom/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L79)

[![Intercom · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#intercom`

Reset before each trial. Keep the steps within a trial together. Open **Case details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Case details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　取消转交，预览客户会看到的内容，再回到转交界面核对草稿。

`Cancel transfer` → `Preview customer message` → `Back to handoff` → `Review transfer`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L48)

**Separate trial · 重置后另试**

**UX.md**　`Preview customer message` → `Customer preview`　·　Undo / 返回　`Back to handoff`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Back to handoff
Customer preview
I will check with dispatch.
Unsent
~~~

</details>

## Review · 设计评审

Keep the transcript beside a short handoff summary. Show recipient and included messages before transfer.

**Trade-off · 取舍**　An instant transfer button may pass an incomplete conversation.

**Check in your project · 项目验收**　Cancel a transfer and verify the draft summary and unsent customer reply remain separate.

**Study prompt · 用户验证**　For internal case notes separate audience and delivery state. Any disclosure of the private summary fails the test.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/intercom.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L525) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← GitBook](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Linear →](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app)
