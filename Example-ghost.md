**Ghost · 邮件简报审稿**

**Review a newsletter draft**　Separate test delivery from the subscriber count. Keep the full audience visibly pending after the editor receives the test. 核对测试与正式收件范围，试发后订阅者投递数仍为零。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　正式发给订阅者之前先给编辑看一封。现在分别有多少人收到了邮件？

<a name="example-ghost"></a>

**Same action · 同一步操作**　`Send test` → `Preview sent to editor`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png" width="49%" align="top" alt="Ghost · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png" width="49%" align="top" alt="Ghost · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png" width="100%" align="top" alt="Ghost · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png" width="100%" align="top" alt="Ghost · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ghost)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Weekend dispatch**
>
> Read the opening of the next issue and check a test delivery.

**Base example · 基础示例**　`Send test` → `Preview sent to editor`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
A new walking route
The river path is open again, just in time for spring.
Audience · 1,208 subscribers
Full delivery pending
Preview sent to editor · 1 recipient
Reset test
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ghost/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ghost-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L34)

**Visual reference · 视觉参考**　Bold editorial headings and contrasting slate bands separate reading from compact black actions.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　正文与发送区分离，测试投递和全量发送显示不同受众与状态。

**Same action · 同一步操作**　`Send test` → `Preview sent to editor`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
A new walking route
The river path is open again, just in time for spring.
Audience · 1,208 subscribers
Full delivery pending
Preview sent to editor · 1 recipient
Reset test
Audit recipients
Subscribers reached
0 / 1208
editor test only
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/ghost/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ghost-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L49)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An editor testing a newsletter needs confirmation that subscribers have yet to receive it.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ghost`

Reset before each trial. Keep the steps within a trial together. Open **Publication** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Publication**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　发送测试邮件，核对正式受众计数，再重置测试。

`Send test` → `Audit recipients` → `Close audit` → `Reset test`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L28)

**Separate trial · 重置后另试**

**UX.md**　`Audit recipients` → `0 of 1,208`　·　Undo / 返回　`Close audit`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
A new walking route
The river path is open again, just in time for spring.
Audience · 1,208 subscribers
Full delivery pending
Send test
Close audit
Audience | Delivered
Editor | 0 of 1
Subscribers | 0 of 1,208
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Put test delivery beside the draft audience summary. Changing to the full list requires an explicit recipient count and a separate send decision.

测试投递紧邻草稿，群发另核对人数与发送意图。

Keep the reading column clean. Place audience and test delivery in a separate review strip before sending.

**Trade-off · 取舍**　An identical button for test and full delivery obscures audience scope.

**Check in your project · 项目验收**　Send a fixture preview to one address. Subscriber delivery remains pending and clearly distinct.

**Study prompt · 用户验证**　For campaign previews log test destinations separately. Any claim of full delivery disqualifies the confirmation.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← DJI](https://github.com/Billy775326/frontend-md/wiki/Example-dji) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-ghost) · [HP →](https://github.com/Billy775326/frontend-md/wiki/Example-hp)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/ghost.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L869) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-ghost)
