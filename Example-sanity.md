[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Sanity · 内容发布前预览

**Preview editorial changes**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sanity/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L453) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L175)

## DESIGN.md

**Visual reference · 视觉参考**　A structured near-black working surface leaves room for visually independent content.

The main task comes first. **Document** follows below. 主任务在上，相关资料在页面下方。

[![Sanity · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/sanity/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L232)

**UX.md**　`Trace requests` → `v18 → displayed`　·　Undo / 返回　`Close trace`

Expose request order alongside the preview revision. When a stale response arrives, record the discard and retain the newer article. 用请求记录核对返回顺序，迟到的旧预览标记为已丢弃，正文仍绑定新修订。

[![Sanity · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sanity`

`Receive late preview` → `Older response ignored`

Reset the UX version before trying the second image. **UX.md**　`Trace requests` → `v18 → displayed`　·　Undo / 返回　`Close trace`

切换到第二版并重置，再按上面的操作复现右图。打开 **Document**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pair editable fields with a preview. Mark the revision rendered in the preview and indicate pending changes.

深色面板标注预览修订，迟到响应不得覆盖新内容。

**Trade-off · 取舍**　An unlabeled live preview can make unsaved edits appear published.

**Check in your project · 项目验收**　Delay preview rendering and type twice. An older response cannot replace the newest revision.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/sanity.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Prisma](https://github.com/Billy775326/frontend-md/wiki/Example-prisma) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Sentry →](https://github.com/Billy775326/frontend-md/wiki/Example-sentry)
