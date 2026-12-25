**Loom · 录屏时间点评论**

**Comment on a recording**　Let reviewers return from a seek to the original comment time. Leave the editable comment pinned to its creation instant. 时间戳可直接定位评论起点，拖动播放器后返回原时间继续输入。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　在一个演示画面写下意见，再去看后半段。别人打开这条评论会落到哪里？

<a name="example-loom"></a>

**Same action · 同一步操作**　`Seek to 01:10` → `Player · 01:10`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png" width="49%" align="top" alt="Loom · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png" width="49%" align="top" alt="Loom · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png" width="100%" align="top" alt="Loom · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png" width="100%" align="top" alt="Loom · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-loom)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Walkthrough feedback**
>
> Leave feedback at the correct point in a product walkthrough.

**Base example · 基础示例**　`Seek to 01:10` → `Player · 01:10`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Walkthrough 01
Player · 01:10
Comment anchored to 00:16
Draft · Please slow down here.
Return to comment
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/loom/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/loom-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L80)

**Visual reference · 视觉参考**　Cobalt actions and generous rounded media surfaces make the video the primary object.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　蓝色操作贴近视频，评论绑定起草时刻，拖动进度后时间锚点不漂移。

**Same action · 同一步操作**　`Seek to 01:10` → `Player · 01:10`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Walkthrough 01
Inspect a second near the comment
12
s · annotation fixed at 16 s
Player · 01:10
Comment anchored to 00:16
Draft · Please slow down here.
Return to comment
Pin comment time
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/loom/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/loom-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L97)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A teammate writing a comment wants to inspect a later frame without moving the original annotation.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#loom`

Reset before each trial. Keep the steps within a trial together. Open **Chapters** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Chapters**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　固定十六秒评论，跳到一分十秒，再回到评论时刻。

`Pin comment time` → `Seek to 01:10` → `Return to comment`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L62)

**Separate trial · 重置后另试**

**UX.md**　`Pin comment time` → `Pinned · 00:16`　·　Undo / 返回　`Unpin time`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Walkthrough 01
Player · 00:16
Comment anchored to 00:16
Draft · Please slow down here.
Seek to 01:10
Unpin time
Pinned · 00:16
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Playback and time · 播放与时间定位](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/playhead.md)　Anchor the comment action to the video time at draft creation. Seeking during composition only changes the anchor on explicit request.

评论锚定起草时刻，拖动后需主动重定时间。

Anchor comments to playback time. Pause when drafting and offer a link back to the exact frame.

**Trade-off · 取舍**　A general discussion below the video forces people to describe positions manually.

**Check in your project · 项目验收**　Start a comment, seek elsewhere and verify the draft keeps its original timestamp.

**Study prompt · 用户验证**　For recorded demos store the frame at draft creation. Ask where another viewer will land when opening the comment.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Linear](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-loom) · [Mintlify →](https://github.com/Billy775326/frontend-md/wiki/Example-mintlify)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/loom.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L541) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-loom)
