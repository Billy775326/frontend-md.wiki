[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# PlanetScale · 数据库分支差异检查

**Compare schema branches**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Schema comparison**
>
> Review the direction of a schema change before merging.

**Base example · 基础示例**　`Swap branches` → `DROP COLUMN`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
feature → main
Reset branches
TABLE orders
− DROP COLUMN region
Removal · Existing values would be lost.
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/planetscale-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/planetscale/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L148)

[![PlanetScale · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png)

**Visual reference · 视觉参考**　One-size monospace, dotted rules and ASCII diagrams favor line-by-line inspection.

## DESIGN.md + UX.md

Keep an explicit before and after schema beside the diff. Reversing branches must also reverse which side would lose values. 在差异下核对源和目标字段，交换分支时列的存在状态和数据风险同时翻转。

**UX.md**　`Compare schemas` → `region absent`　·　Undo / 返回　`Hide schemas`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
main → feature
Swap branches
TABLE orders
+ ADD COLUMN region TEXT
1 addition
Hide schemas
Branch | orders
main | region absent
feature | region TEXT
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/planetscale-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/planetscale/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L173)

[![PlanetScale · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#planetscale`

Choose a version and reset before each action. Open **Schema notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Schema notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep source and target pinned above a schema diff. Group changed columns under their table.

等宽差异区固定源和目标，交换分支后对应列的增减方向翻转。

**Trade-off · 取舍**　A count of changed tables alone hides destructive column changes.

**Check in your project · 项目验收**　Swap source and target and verify an added column becomes a removal.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/planetscale.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L429) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Oracle](https://github.com/Billy775326/frontend-md/wiki/Example-oracle) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [PostHog →](https://github.com/Billy775326/frontend-md/wiki/Example-posthog)
