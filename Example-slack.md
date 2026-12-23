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

The wide layout places the channel, two threads and the active reply together. Check the recipient and draft when switching threads. 宽屏并列频道、讨论和回复。切换两条讨论，核对收件人和各自的草稿。

[![Slack · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#slack`

`Sprint notes` → `Thread 2`

Open **Channel details** and press Esc to return. In the UX version, inspect **Launch plan** alongside your work. Try **Focus** to hide the panel.

打开 **Channel details**，按 Esc 返回。切到第二版，可在工作区旁核对 **Launch plan**，再点 **Focus** 收起资料区。

## Review · 设计评审

Keep the parent message above the thread composer. Separate replying in the thread from explicitly sharing a reply to the channel.

深紫区标明频道，回复框紧贴原消息，切换讨论串分别保留草稿，转发到频道需明确选择。

**Trade-off · 取舍**　A single unlabeled composer can send a private draft to a wider audience than intended.

**Check in your project · 项目验收**　Switch between two threads with unsent drafts. Each draft returns under the correct parent and channel sharing stays off.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/slack.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← SAP](https://github.com/Billy775326/frontend-md/wiki/Example-sap) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Todoist →](https://github.com/Billy775326/frontend-md/wiki/Example-todoist)
