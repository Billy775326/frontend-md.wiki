[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Slack · 频道内回复讨论串

**Reply inside a channel thread**

**给参与者的任务**　分别给两个讨论写不同回复。其中一条考虑发到频道，切回另一条后说明谁会看到它。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A contributor drafting two replies must know whether a message will reach the thread or the entire channel.

**体验目标**　深紫区标明频道，回复框紧贴原消息，切换讨论串分别保留草稿，转发到频道需明确选择。

Both images show the result of **Sprint notes**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Design conversations**
>
> Coordinate the upcoming launch and review notes from the last sprint.

**Base example · 基础示例**　`Sprint notes` → `Thread 2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
# product
Launch plan
Sprint notes
Two open threads
Thread 2 · Mina
What changed?
Reply to Mina · Prototype reviewed
Reply in thread
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/slack-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/slack/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L170)

[![Slack · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)

**Visual reference · 视觉参考**　Aubergine anchors the workspace, with pale lavender contrast and blue inline references.

## DESIGN.md + UX.md

Preview channel sharing for one thread only. Keep each recipient and draft separate, and require a fresh decision after a thread switch. 只预览当前讨论串转到频道的内容，切换时关闭预览，分别保留给 Evan 和 Mina 的草稿。

**Same action · 同一步操作**　`Sprint notes` → `Thread 2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Thread
Sprint notes
Author
Mina
Channel
#product
# product
Launch plan
Sprint notes
Two open threads
Thread 2 · Mina
What changed?
Reply to Mina · Prototype reviewed
Thread only · Channel sharing off
Preview channel share
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/slack-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/slack/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L194)

[![Slack · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#slack`

Reset before each trial. Keep the steps within a trial together. Open **Channel details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Channel details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　预览第一条的频道分享，换到冲刺讨论，核对收件人，再回到发布计划。

`Preview channel share` → `Sprint notes` → `Launch plan` → `Preview channel share`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L120)

**Separate trial · 重置后另试**

**UX.md**　`Preview channel share` → `Evan → #product`　·　Undo / 返回　`Cancel preview`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
# product
Launch plan
Sprint notes
Two open threads
Thread 1 · Evan
Ready to launch?
Reply to Evan · Waiting for QA
Thread only · Channel sharing off
Cancel preview
Evan → #product
Waiting for QA
Preview only · Nothing posted
~~~

</details>

## Review · 设计评审

Keep the parent message above the thread composer. Separate replying in the thread from explicitly sharing a reply to the channel.

**Trade-off · 取舍**　A single unlabeled composer can send a private draft to a wider audience than intended.

**Check in your project · 项目验收**　Switch between two threads with unsent drafts. Each draft returns under the correct parent and channel sharing stays off.

**Study prompt · 用户验证**　In group support chat keep draft and broadcast intent distinct. Ask who could read each message and count accidental audience switches.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/slack.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L589) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← SAP](https://github.com/Billy775326/frontend-md/wiki/Example-sap) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Todoist →](https://github.com/Billy775326/frontend-md/wiki/Example-todoist)
