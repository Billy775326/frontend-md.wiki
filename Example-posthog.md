[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# PostHog · 会话回放定位

**Link a replay to an event**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/posthog/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L437) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L156)

## DESIGN.md

**Visual reference · 视觉参考**　A cream documentation surface and playful marginal illustrations invite exploration.

The main task comes first. **Recording** follows below. 主任务在上，相关资料在页面下方。

[![PostHog · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/posthog/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L200)

**UX.md**　`Bookmark 00:06` → `Saved · 00:06`　·　Undo / 返回　`Clear bookmark`

Bookmark playback before seeking to the error. Offer a return to the captured time without forcing replay from the beginning. 查错前记下当前时间，定位错误后仍可回到刚才的播放点。

[![PostHog · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#posthog`

`Inspect error` → `00:42 paused`

Reset the UX version before trying the second image. **UX.md**　`Bookmark 00:06` → `Saved · 00:06`　·　Undo / 返回　`Clear bookmark`

切换到第二版并重置，再按上面的操作复现右图。打开 **Recording**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep illustration outside the replay. Link timeline markers to an event list with precise times.

暖色边栏承载事件说明，定位错误后从原时间继续回放。

**Trade-off · 取舍**　A separate event browser breaks playback context.

**Check in your project · 项目验收**　Select a recorded error, inspect its properties and resume from the same timestamp.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/posthog.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← PlanetScale](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Prisma →](https://github.com/Billy775326/frontend-md/wiki/Example-prisma)
