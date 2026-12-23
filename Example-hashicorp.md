[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# HashiCorp · 基础设施变更审核

**Review infrastructure changes**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/hashicorp/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L389) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L87)

## DESIGN.md

**Visual reference · 视觉参考**　Product-specific accents divide a black canvas into recognizable tool contexts.

The main task comes first. **Workspace** follows below. 主任务在上，相关资料在页面下方。

[![HashiCorp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/hashicorp/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L100)

**UX.md**　`Review removal` → `1 add · 1 edit · 1 delete`　·　Undo / 返回　`Close removal review`

Keep the destructive resource name in a dedicated review line. Summarize the whole plan separately from the active filter. 单独核对将删除的资源，筛选仅删除项时依然可见整体增改删数量。

[![HashiCorp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#hashicorp`

`Removals only` → `1 of 3 changes`

Reset the UX version before trying the second image. **UX.md**　`Review removal` → `1 add · 1 edit · 1 delete`　·　Undo / 返回　`Close removal review`

切换到第二版并重置，再按上面的操作复现右图。打开 **Workspace**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show environment and affected resources above the plan. Use text and symbols for additions and removals.

产品色标识工具，文字区分增减，筛选删除项仍能看到整体变更量。

**Trade-off · 取舍**　Reusing product colors for severity creates ambiguous warnings.

**Check in your project · 项目验收**　Filter to removals and confirm the overall pending count remains visible.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/hashicorp.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Docker](https://github.com/Billy775326/frontend-md/wiki/Example-docker) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Mixpanel →](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel)
