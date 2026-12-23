[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# PlanetScale · 数据库分支差异检查

**Compare schema branches**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/planetscale/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L429) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L148)

## DESIGN.md

**Visual reference · 视觉参考**　One-size monospace, dotted rules and ASCII diagrams favor line-by-line inspection.

The main task comes first. **Schema notes** follows below. 主任务在上，相关资料在页面下方。

[![PlanetScale · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png)

## DESIGN.md + UX.md

Keep the working surface visible while inspecting a setting. Zoom in or collapse the inspector for more space. 在工作区旁核对设置，可放大画布或收起检查器，保留编辑状态。

[![PlanetScale · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#planetscale`

`Swap branches` → `DROP COLUMN`

Open **Schema notes** and press Esc to return. In the UX version, inspect **Source** alongside your work. Try **Focus** to hide the panel.

打开 **Schema notes**，按 Esc 返回。切到第二版，可在工作区旁核对 **Source**，再点 **Focus** 收起资料区。

## Review · 设计评审

Keep source and target pinned above a schema diff. Group changed columns under their table.

等宽差异区固定源和目标，交换分支后对应列的增减方向翻转。

**Trade-off · 取舍**　A count of changed tables alone hides destructive column changes.

**Check in your project · 项目验收**　Swap source and target and verify an added column becomes a removal.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/planetscale.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Oracle](https://github.com/Billy775326/frontend-md/wiki/Example-oracle) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [PostHog →](https://github.com/Billy775326/frontend-md/wiki/Example-posthog)
