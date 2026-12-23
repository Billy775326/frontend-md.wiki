[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# HashiCorp · 基础设施变更审核

**Review infrastructure changes**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Infrastructure plan**
>
> Check the resources affected by this staging change.

**Base example · 基础示例**　`Removals only` → `1 of 3 changes`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Staging · 3 changes
All changes
−  cache.legacy
1 of 3 changes · Removal
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hashicorp-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/hashicorp/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L87)

[![HashiCorp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png)

**Visual reference · 视觉参考**　Product-specific accents divide a black canvas into recognizable tool contexts.

## DESIGN.md + UX.md

Keep the destructive resource name in a dedicated review line. Summarize the whole plan separately from the active filter. 单独核对将删除的资源，筛选仅删除项时依然可见整体增改删数量。

**UX.md**　`Review removal` → `1 add · 1 edit · 1 delete`　·　Undo / 返回　`Close removal review`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close removal review
1 add · 1 edit · 1 delete
Delete · cache.legacy
Staging only · Plan unchanged
Staging · 3 changes
Removals only
+  subnet.preview
~  route.private
−  cache.legacy
Review before applying
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hashicorp-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/hashicorp/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L100)

[![HashiCorp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#hashicorp`

Choose a version and reset before each action. Open **Workspace** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Workspace**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show environment and affected resources above the plan. Use text and symbols for additions and removals.

产品色标识工具，文字区分增减，筛选删除项仍能看到整体变更量。

**Trade-off · 取舍**　Reusing product colors for severity creates ambiguous warnings.

**Check in your project · 项目验收**　Filter to removals and confirm the overall pending count remains visible.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/hashicorp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L389) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Docker](https://github.com/Billy775326/frontend-md/wiki/Example-docker) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Mixpanel →](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel)
