[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Prisma · 数据模型关系查看

**Inspect model relations**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/prisma/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L445) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L165)

## DESIGN.md

**Visual reference · 视觉参考**　Soft white cards on a subtle paper texture give related objects distinct boundaries.

The main task comes first. **Model fields** follows below. 主任务在上，相关资料在页面下方。

[![Prisma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/prisma/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L214)

**UX.md**　`Trace record IDs` → `Depth 1 · Kai`　·　Undo / 返回　`Hide ID path`

Label every hop by record ID and depth. A self-reference should extend the breadcrumb by one level, with a direct return to Kai. 自引用关系按深度和记录编号逐级展开，可直接回到上一级用户。

[![Prisma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#prisma`

`Follow manager` → `manager.manager`

Reset the UX version before trying the second image. **UX.md**　`Trace record IDs` → `Depth 1 · Kai`　·　Undo / 返回　`Hide ID path`

切换到第二版并重置，再按上面的操作复现右图。打开 **Model fields**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show a selected model with its immediate relations. Follow a relation to the matching field and retain a breadcrumb.

白色卡片只展开相邻关系，自引用可逐级返回，避免无限展开。

**Trade-off · 取舍**　Rendering every relation at once obscures field names in a large schema.

**Check in your project · 项目验收**　Follow a self-reference twice and navigate back without growing an infinite tree.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/prisma.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← PostHog](https://github.com/Billy775326/frontend-md/wiki/Example-posthog) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Sanity →](https://github.com/Billy775326/frontend-md/wiki/Example-sanity)
