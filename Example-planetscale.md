[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# PlanetScale · 数据库分支差异检查

**Compare schema branches**

**给参与者的任务**　调换两条分支的比较方向，哪个方向可能丢失已有地区数据？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A schema reviewer needs to catch a change that becomes destructive when branch direction reverses.

**体验目标**　等宽差异区固定源和目标，交换分支后对应列的增减方向翻转。

Both images show the result of **Swap branches**. 两版在同一步截图，其他操作见下方试走路径。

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

**Same action · 同一步操作**　`Swap branches` → `DROP COLUMN`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
feature
Remove region
main
feature → main
Reset branches
TABLE orders
− DROP COLUMN region
Removal · Existing values would be lost.
Compare schemas
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/planetscale-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/planetscale/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L173)

[![PlanetScale · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#planetscale`

Reset before each trial. Keep the steps within a trial together. Open **Schema notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Schema notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　查看两侧字段，交换源与目标，解释删除风险，再恢复方向。

`Compare schemas` → `Swap branches` → `Reset branches`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L108)

**Separate trial · 重置后另试**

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

## Review · 设计评审

Keep source and target pinned above a schema diff. Group changed columns under their table.

**Trade-off · 取舍**　A count of changed tables alone hides destructive column changes.

**Check in your project · 项目验收**　Swap source and target and verify an added column becomes a removal.

**Study prompt · 用户验证**　For folder reconciliation name both endpoints. A prediction of an addition when values would be dropped invalidates the layout.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/planetscale.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L429) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Oracle](https://github.com/Billy775326/frontend-md/wiki/Example-oracle) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [PostHog →](https://github.com/Billy775326/frontend-md/wiki/Example-posthog)
