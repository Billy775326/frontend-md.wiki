[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Threads · 社交回复链阅读

**Read a reply chain**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/threads/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L957) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L200)

## DESIGN.md

**Visual reference · 视觉参考**　System typography and hairline divisions make the post the dominant element.

The main task comes first. **Conversation details** follows below. 主任务在上，相关资料在页面下方。

[![Threads · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/threads/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L243)

**UX.md**　`Reply to Robin` → `Draft for Robin`　·　Undo / 返回　`Hide reply`

Attach the composer to Robin’s reply. Keep the author and the in-progress text together when older replies expand above it. 把回复框绑定 Robin，展开上方旧回复后保留收件人和草稿。

[![Threads · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#threads`

`Show earlier replies` → `Nora replied`

Reset the UX version before trying the second image. **UX.md**　`Reply to Robin` → `Draft for Robin`　·　Undo / 返回　`Hide reply`

切换到第二版并重置，再按上面的操作复现右图。打开 **Conversation details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show the parent above a focused reply chain. Expand intervening replies on demand and preserve the reading anchor.

细线分隔回复，保留父帖，展开上方分支不改变当前阅读锚点。

**Trade-off · 取舍**　Flattening all replies obscures who answered whom.

**Check in your project · 项目验收**　Expand a hidden branch above the current reply and verify the same parent and reply remain identifiable.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/threads.md) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

---

[← The Verge](https://github.com/Billy775326/frontend-md/wiki/Example-theverge) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Uber →](https://github.com/Billy775326/frontend-md/wiki/Example-uber)
