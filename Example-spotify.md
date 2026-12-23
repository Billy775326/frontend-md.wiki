[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Spotify · 播放队列排序

**Reorder a playback queue**

**给参与者的任务**　保持当前曲目播放，把 Echo 放到下一首。还原队列后播放进度变了吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A listener wants Echo next without restarting Orbit.

**体验目标**　深色队列固定当前播放栏，调整下一首不打断播放进度。

Both images show the result of **Move Echo to next**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spotify-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/spotify/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L127)

[![Spotify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png)

**Visual reference · 视觉参考**　Album artwork supplies color within layered near-black surfaces.

## DESIGN.md + UX.md

Use a compact now-playing view while rearranging the queue. Preserve the playhead and cover identity throughout an undo. 折叠封面后仍保留当前曲目与进度，重排或撤销只更新接下来播放的歌曲。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spotify-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spotify/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L151)

[![Spotify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#spotify`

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

## Review · 设计评审

Keep the current track and transport fixed while reordering upcoming tracks. Offer keyboard move actions.

**Trade-off · 取舍**　Moving the active player together with the list can interrupt control of playback.

**Check in your project · 项目验收**　Move the last item to next and verify the current track and playhead continue unchanged.

**Study prompt · 用户验证**　For podcast queues store playback independently of queue position. Ask what plays now and what comes next.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/spotify.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L933) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← SpaceX](https://github.com/Billy775326/frontend-md/wiki/Example-spacex) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Suno →](https://github.com/Billy775326/frontend-md/wiki/Example-suno)
