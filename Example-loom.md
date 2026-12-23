[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Loom · 录屏时间点评论

**Comment on a recording**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/loom-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/loom/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L92)

[![Loom · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png)

**Visual reference · 视觉参考**　Cobalt actions and generous rounded media surfaces make the video the primary object.

## DESIGN.md + UX.md

Let reviewers return from a seek to the original comment time. Leave the editable comment pinned to its creation instant. 时间戳可直接定位评论起点，拖动播放器后返回原时间继续输入。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/loom-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/loom/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L112)

[![Loom · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#loom`

Choose a version and reset before each action. Open **Chapters** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Chapters**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Anchor comments to playback time. Pause when drafting and offer a link back to the exact frame.

蓝色操作贴近视频，评论绑定起草时刻，拖动进度后时间锚点不漂移。

**Trade-off · 取舍**　A general discussion below the video forces people to describe positions manually.

**Check in your project · 项目验收**　Start a comment, seek elsewhere and verify the draft keeps its original timestamp.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/loom.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L541) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Linear](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Mintlify →](https://github.com/Billy775326/frontend-md/wiki/Example-mintlify)
