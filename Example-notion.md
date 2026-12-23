[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Notion · 共享文档大纲整理

**Organize a shared outline**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/notion/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L565) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L132)

## DESIGN.md

**Visual reference · 视觉参考**　Illustrative note motifs and an assertive navy opening establish a hierarchy of blocks.

The main task comes first. **Document outline** follows below. 主任务在上，相关资料在页面下方。

[![Notion · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/notion/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L160)

**UX.md**　`Preview hierarchy` → `Planning / Launch`　·　Undo / 返回　`Close hierarchy`

Preview the entire subtree before changing indentation. Show the resulting path and keep both child blocks in their original order on undo. 缩进前预览整棵子树，改变层级时保留两个子块，撤销后回原位置。

[![Notion · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#notion`

`Indent launch` → `Nested under planning`

Reset the UX version before trying the second image. **UX.md**　`Preview hierarchy` → `Planning / Launch`　·　Undo / 返回　`Close hierarchy`

切换到第二版并重置，再按上面的操作复现右图。打开 **Document outline**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep editing actions local to the focused block. Show indentation and a destination preview for moves.

文档块聚焦后显示操作，移动时预览层级，撤销保留整棵子树。

**Trade-off · 取舍**　An always-visible toolbar on every block breaks reading continuity.

**Check in your project · 项目验收**　Indent a heading with children and undo. The subtree returns to its original position.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/notion.md) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← monday.com](https://github.com/Billy775326/frontend-md/wiki/Example-monday) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Resend →](https://github.com/Billy775326/frontend-md/wiki/Example-resend)
