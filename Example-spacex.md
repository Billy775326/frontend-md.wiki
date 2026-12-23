[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# SpaceX · 任务时间线跟踪

**Track a mission timeline**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/spacex/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L925) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L152)

## DESIGN.md

**Visual reference · 视觉参考**　White uppercase headings and full-bleed imagery stand out against black.

The main task comes first. **Flight plan** follows below. 主任务在上，相关资料在页面下方。

[![SpaceX · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spacex/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L182)

**UX.md**　`Add Beijing time` → `22:00`　·　Undo / 返回　`UTC only`

Attach a time conversion to the mission clock independently of video. Propagate schedule changes to both zones together. 在暂停视频时也能查看北京时间，延期后两地时钟同步更新。

[![SpaceX · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#spacex`

`Delay 30 min` → `14:30 UTC`

Reset the UX version before trying the second image. **UX.md**　`Add Beijing time` → `22:00`　·　Undo / 返回　`UTC only`

切换到第二版并重置，再按上面的操作复现右图。打开 **Flight plan**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Give the current milestone a text timeline below the media. Pair countdowns with an absolute time and zone.

黑色影像下保留独立时间线，暂停视频后仍可查看延期状态和时区。

**Trade-off · 取舍**　A video-only status page hides changes when playback is unavailable.

**Check in your project · 项目验收**　Pause media and delay the scheduled event. The new time and status remain readable.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/spacex.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← PlayStation](https://github.com/Billy775326/frontend-md/wiki/Example-playstation) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Spotify →](https://github.com/Billy775326/frontend-md/wiki/Example-spotify)
