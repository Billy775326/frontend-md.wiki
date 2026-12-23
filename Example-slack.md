[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Slack · 频道内回复讨论串

**Reply inside a channel thread**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/slack/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L589) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L182)

## DESIGN.md

**Visual reference · 视觉参考**　Aubergine anchors the workspace, with pale lavender contrast and blue inline references.

The main task comes first. **Channel details** follows below. 主任务在上，相关资料在页面下方。

[![Slack · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/slack/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L209)

**UX.md**　`Preview channel share` → `Evan → #product`　·　Undo / 返回　`Cancel preview`

Preview channel sharing for one thread only. Keep each recipient and draft separate, and require a fresh decision after a thread switch. 只预览当前讨论串转到频道的内容，切换时关闭预览，分别保留给 Evan 和 Mina 的草稿。

[![Slack · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#slack`

`Sprint notes` → `Thread 2`

Reset the UX version before trying the second image. **UX.md**　`Preview channel share` → `Evan → #product`　·　Undo / 返回　`Cancel preview`

切换到第二版并重置，再按上面的操作复现右图。打开 **Channel details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the parent message above the thread composer. Separate replying in the thread from explicitly sharing a reply to the channel.

深紫区标明频道，回复框紧贴原消息，切换讨论串分别保留草稿，转发到频道需明确选择。

**Trade-off · 取舍**　A single unlabeled composer can send a private draft to a wider audience than intended.

**Check in your project · 项目验收**　Switch between two threads with unsent drafts. Each draft returns under the correct parent and channel sharing stays off.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/slack.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← SAP](https://github.com/Billy775326/frontend-md/wiki/Example-sap) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Todoist →](https://github.com/Billy775326/frontend-md/wiki/Example-todoist)
