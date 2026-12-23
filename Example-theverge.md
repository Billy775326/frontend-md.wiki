[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# The Verge · 科技资讯速览

**Scan a technology news feed**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/theverge/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L949) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L186)

## DESIGN.md

**Visual reference · 视觉参考**　Heavy display lettering and an almost black canvas make headline scale a strong signal.

The main task comes first. **More stories** follows below. 主任务在上，相关资料在页面下方。

[![The Verge · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/theverge/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L232)

**UX.md**　`Save 09:18 story` → `Saved · 09:18`　·　Undo / 返回　`Remove saved story`

Pin a story by its publication time in the reading list. Keep it reachable even as the large cover headline changes. 把时间流中正在看的文章加入稍后阅读，头条更新时保留原标题与时间。

[![The Verge · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#theverge`

`Refresh lead` → `New lead`

Reset the UX version before trying the second image. **UX.md**　`Save 09:18 story` → `Saved · 09:18`　·　Undo / 返回　`Remove saved story`

切换到第二版并重置，再按上面的操作复现右图。打开 **More stories**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Separate the lead story from a compact chronological stream with explicit times and read state.

粗重标题突出头条，时间流紧凑排列，头条更新不打断旧文返回。

**Trade-off · 取舍**　Applying headline scale to every item erases editorial hierarchy.

**Check in your project · 项目验收**　Return from an older item after the lead story changes. Restore the same feed entry.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/theverge.md) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Suno](https://github.com/Billy775326/frontend-md/wiki/Example-suno) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Threads →](https://github.com/Billy775326/frontend-md/wiki/Example-threads)
