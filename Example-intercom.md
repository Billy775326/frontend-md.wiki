**Intercom · 客服会话转接**

**Hand a case to support**　Isolate the customer view from the internal handoff. Render only the current unsent customer reply and restore both drafts on return. 切到客户可见预览时只显示对外回复，内部联系摘要留在原处，返回后分别恢复。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　先写一段内部交接信息和一段给客户的回复。放弃交接后，哪些内容可能让客户看到？

<a name="example-intercom"></a>

**Same action · 同一步操作**　`Cancel transfer` → `Transfer canceled`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png" width="49%" align="top" alt="Intercom · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png" width="49%" align="top" alt="Intercom · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png" width="100%" align="top" alt="Intercom · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png" width="100%" align="top" alt="Intercom · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-intercom)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/intercom/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L65)

**Visual reference · 视觉参考**　Soft cream, charcoal text and vivid orange give the main decision clear priority.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖白对话区旁预览接收方与转交摘要，取消时分别保留内外草稿。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/intercom/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L79)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A support agent reconsidering a handoff must keep the private summary separate from the customer reply.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#intercom`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Keep the handoff recipient beside the warm conversation preview. An external message must start from its own draft after cancelling an internal transfer.

转交预览紧邻接收人，取消后内外草稿仍隔离。

Keep the transcript beside a short handoff summary. Show recipient and included messages before transfer.

**Trade-off · 取舍**　An instant transfer button may pass an incomplete conversation.

**Check in your project · 项目验收**　Cancel a transfer and verify the draft summary and unsent customer reply remain separate.

**Study prompt · 用户验证**　For internal case notes separate audience and delivery state. Any disclosure of the private summary fails the test.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← GitBook](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-intercom) · [Linear →](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/intercom.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L525) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-intercom)
