[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Intercom · 客服会话转接

**Hand a case to support**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/intercom/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L525) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L65)

## DESIGN.md

**Visual reference · 视觉参考**　Soft cream, charcoal text and vivid orange give the main decision clear priority.

The main task comes first. **Case details** follows below. 主任务在上，相关资料在页面下方。

[![Intercom · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/intercom/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L79)

**UX.md**　`Preview customer message` → `Customer preview`　·　Undo / 返回　`Back to handoff`

Isolate the customer view from the internal handoff. Render only the current unsent customer reply and restore both drafts on return. 切到客户可见预览时只显示对外回复，内部联系摘要留在原处，返回后分别恢复。

[![Intercom · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#intercom`

`Cancel transfer` → `Transfer canceled`

Reset the UX version before trying the second image. **UX.md**　`Preview customer message` → `Customer preview`　·　Undo / 返回　`Back to handoff`

切换到第二版并重置，再按上面的操作复现右图。打开 **Case details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the transcript beside a short handoff summary. Show recipient and included messages before transfer.

暖白对话区旁预览接收方与转交摘要，取消时分别保留内外草稿。

**Trade-off · 取舍**　An instant transfer button may pass an incomplete conversation.

**Check in your project · 项目验收**　Cancel a transfer and verify the draft summary and unsent customer reply remain separate.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/intercom.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← GitBook](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Linear →](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app)
