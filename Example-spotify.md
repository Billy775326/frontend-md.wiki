[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Spotify · 播放队列排序

**Reorder a playback queue**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/spotify/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L933) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L163)

## DESIGN.md

**Visual reference · 视觉参考**　Album artwork supplies color within layered near-black surfaces.

The main task comes first. **Session** follows below. 主任务在上，相关资料在页面下方。

[![Spotify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spotify/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L193)

**UX.md**　`Compact player` → `Now playing · Orbit`　·　Undo / 返回　`Expand cover`

Use a compact now-playing view while rearranging the queue. Preserve the playhead and cover identity throughout an undo. 折叠封面后仍保留当前曲目与进度，重排或撤销只更新接下来播放的歌曲。

[![Spotify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#spotify`

`Move Echo to next` → `Next · Echo`

Reset the UX version before trying the second image. **UX.md**　`Compact player` → `Now playing · Orbit`　·　Undo / 返回　`Expand cover`

切换到第二版并重置，再按上面的操作复现右图。打开 **Session**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the current track and transport fixed while reordering upcoming tracks. Offer keyboard move actions.

深色队列固定当前播放栏，调整下一首不打断播放进度。

**Trade-off · 取舍**　Moving the active player together with the list can interrupt control of playback.

**Check in your project · 项目验收**　Move the last item to next and verify the current track and playhead continue unchanged.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/spotify.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← SpaceX](https://github.com/Billy775326/frontend-md/wiki/Example-spacex) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Suno →](https://github.com/Billy775326/frontend-md/wiki/Example-suno)
