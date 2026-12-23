[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Intercom · 客服会话转接

**Hand a case to support**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/intercom/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L79)

[![Intercom · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#intercom`

Choose a version and reset before each action. Open **Case details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Case details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the transcript beside a short handoff summary. Show recipient and included messages before transfer.

暖白对话区旁预览接收方与转交摘要，取消时分别保留内外草稿。

**Trade-off · 取舍**　An instant transfer button may pass an incomplete conversation.

**Check in your project · 项目验收**　Cancel a transfer and verify the draft summary and unsent customer reply remain separate.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/intercom.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L525) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← GitBook](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Linear →](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app)
