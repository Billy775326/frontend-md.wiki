**Spotify · 播放队列排序**

**Reorder a playback queue**　Use a compact now-playing view while rearranging the queue. Preserve the playhead and cover identity throughout an undo. 折叠封面后仍保留当前曲目与进度，重排或撤销只更新接下来播放的歌曲。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　保持当前曲目播放，把 Echo 放到下一首。还原队列后播放进度变了吗？

<a name="example-spotify"></a>

**Same action · 同一步操作**　`Move Echo to next` → `Next · Echo`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png" width="49%" align="top" alt="Spotify · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png" width="49%" align="top" alt="Spotify · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png" width="100%" align="top" alt="Spotify · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png" width="100%" align="top" alt="Spotify · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-spotify)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Up next**
>
> Arrange the next two tracks without restarting the current song.

**Base example · 基础示例**　`Move Echo to next` → `Next · Echo`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Orbit
Orbit · 01:12
Play queue
Next · Echo
03 Iris
Undo reorder
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/spotify/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spotify-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L127)

**Visual reference · 视觉参考**　Album artwork supplies color within layered near-black surfaces.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色队列固定当前播放栏，调整下一首不打断播放进度。

**Same action · 同一步操作**　`Move Echo to next` → `Next · Echo`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Orbit
Orbit · 01:12
Play queue
Next · Echo
03 Iris
Undo reorder
Compact player
Orbit · 01:12
Echo
Iris
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spotify/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spotify-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L151)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A listener wants Echo next without restarting Orbit.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#spotify`

Reset before each trial. Keep the steps within a trial together. Open **Session** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Session**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　缩起播放器，把 Echo 提到下一首，撤销后检查播放位置。

`Compact player` → `Move Echo to next` → `Undo move`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L94)

**Separate trial · 重置后另试**

**UX.md**　`Compact player` → `Now playing · Orbit`　·　Undo / 返回　`Expand cover`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Expand cover
Now playing · Orbit · 01:12
Next · Iris
03 · Echo
Move Echo to next
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Queue decisions · 队列处理](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/queue.md)　Keep the play bar fixed while reordering the dark queue. When a track ends mid-move, resolve the next item by queue entry ID.

移动队列不中断播放，切歌时按队列条目标识核对。

Keep the current track and transport fixed while reordering upcoming tracks. Offer keyboard move actions.

**Trade-off · 取舍**　Moving the active player together with the list can interrupt control of playback.

**Check in your project · 项目验收**　Move the last item to next and verify the current track and playhead continue unchanged.

**Study prompt · 用户验证**　For podcast queues store playback independently of queue position. Ask what plays now and what comes next.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← SpaceX](https://github.com/Billy775326/frontend-md/wiki/Example-spacex) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-spotify) · [Suno →](https://github.com/Billy775326/frontend-md/wiki/Example-suno)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/spotify.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L933) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-spotify)
