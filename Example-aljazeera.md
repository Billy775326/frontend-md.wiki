**Al Jazeera · 突发事件跟进**

**Follow a developing story**　Let a reader mark the current bulletin before loading updates. Keep the earlier headline directly reachable as newer entries arrive. 先记住 10:30 的报道，再加载积压消息，仍可在原文旁找到阅读标记。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　先读十点半的报道，再补看后来的三条消息。回来后从哪条继续？

<a name="example-aljazeera"></a>

**Same action · 同一步操作**　`Show 3 updates` → `10:45`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design.png" width="49%" align="top" alt="Al Jazeera · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design-ux.png" width="49%" align="top" alt="Al Jazeera · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design.png" width="100%" align="top" alt="Al Jazeera · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design-ux.png" width="100%" align="top" alt="Al Jazeera · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-aljazeera)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **New rail line opens**
>
> Passengers gather at the station for the first train on a new rail link.

**Base example · 基础示例**　`Show 3 updates` → `10:45`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
LIVE
Hide new entries
10:45 · First passengers arrive10:38 · Service begins10:33 · Doors open
Reading · 10:30
Platform opens to visitors
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/aljazeera/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/aljazeera-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L16)

**Visual reference · 视觉参考**　Dense Roboto headlines sit on white with a single orange section marker.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　橙色栏目条标出直播更新，阅读旧消息时先提示条数，主动加载后再插入。

**Same action · 同一步操作**　`Show 3 updates` → `10:45`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
10:33
10:38
10:45
Mark 10:30
LIVE
Hide new entries
10:45 · First passengers arrive10:38 · Service begins10:33 · Doors open
Reading · 10:30
Platform opens to visitors
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/aljazeera/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/aljazeera-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L18)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A commuter reading an earlier dispatch wants to see what happened next without losing the update they were reading.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#aljazeera`

Reset before each trial. Keep the steps within a trial together. Open **Background** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Background**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　标记十点半消息，载入三条更新，找回标记并收起新增内容。

`Mark 10:30` → `Show 3 updates` → `Hide new entries`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L10)

**Separate trial · 重置后另试**

**UX.md**　`Mark 10:30` → `Marked · 10:30`　·　Undo / 返回　`Remove marker`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Remove marker
LIVE
Show 3 updates
3 updates waiting
Marked · 10:30
Platform opens to visitors
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Live updates · 实时变化](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/live.md)　Collect arrivals in the orange live strip while the reader is deep in an update. Corrections to that update should appear beside it immediately.

新增消息在直播条排队，当前消息的勘误就地显示。

Separate verified updates by timestamp. Offer a new-updates control above the current reading position.

**Trade-off · 取舍**　Prepending live paragraphs automatically can displace the reader mid-sentence.

**Check in your project · 项目验收**　Receive three updates while reading an older entry. They appear above it only on request.

**Study prompt · 用户验证**　For live incident notes hold the reader’s anchor until they request fresh items. Count lost positions after insertion.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← 1win](https://github.com/Billy775326/frontend-md/wiki/Example-1win) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-aljazeera) · [Apple →](https://github.com/Billy775326/frontend-md/wiki/Example-apple)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/aljazeera.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L845) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

[↑ Compare · 返回对照图](#user-content-example-aljazeera)
