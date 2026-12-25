**Prisma · 数据模型关系查看**

**Inspect model relations**　Label every hop by record ID and depth. A self-reference should extend the breadcrumb by one level, with a direct return to Kai. 自引用关系按深度和记录编号逐级展开，可直接回到上一级用户。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　沿经理关系再走一层。遇到相同的模型名时，怎样判断自己是否回到了同一个人？

<a name="example-prisma"></a>

**Same action · 同一步操作**　`Follow manager` → `manager.manager`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png" width="49%" align="top" alt="Prisma · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png" width="49%" align="top" alt="Prisma · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png" width="100%" align="top" alt="Prisma · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png" width="100%" align="top" alt="Prisma · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-prisma)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Model relations**
>
> Follow a reporting relationship through the user model.

**Base example · 基础示例**　`Follow manager` → `manager.manager`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
User
→
manager
→ manager
Morgan
Model · User
Back to Kai
user.manager.manager
id: 302
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/prisma/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/prisma-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L165)

**Visual reference · 视觉参考**　Soft white cards on a subtle paper texture give related objects distinct boundaries.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白色卡片只展开相邻关系，自引用可逐级返回，避免无限展开。

**Same action · 同一步操作**　`Follow manager` → `manager.manager`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
User
Kai #117
Morgan #302
Trace record IDs
User
→
manager
→ manager
Morgan
Model · User
Back to Kai
user.manager.manager
id: 302
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/prisma/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/prisma-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L214)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A developer following a self-referencing manager relation needs to return by record identity.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#prisma`

Reset before each trial. Keep the steps within a trial together. Open **Model fields** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Model fields**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　展示记录编号，向上跟随一次，再回到 Kai，确认重复模型没有混淆层级。

`Trace record IDs` → `Follow manager` → `Back to Kai`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L126)

**Separate trial · 重置后另试**

**UX.md**　`Trace record IDs` → `Depth 1 · Kai`　·　Undo / 返回　`Hide ID path`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide ID path
Depth 1 · Kai #117
User
→
manager
Kai
Model · User
Follow manager
user.manager
id: 117
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Expand one relation from a white model card. Self-relations need a breadcrumb back to the previous occurrence, even when labels repeat.

每次展开一层关系，自引用按访问层级返回。

Show a selected model with its immediate relations. Follow a relation to the matching field and retain a breadcrumb.

**Trade-off · 取舍**　Rendering every relation at once obscures field names in a large schema.

**Check in your project · 项目验收**　Follow a self-reference twice and navigate back without growing an infinite tree.

**Study prompt · 用户验证**　In an organizational chart distinguish role from person. Ask for both IDs and watch for repeated visits to the same node.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← PostHog](https://github.com/Billy775326/frontend-md/wiki/Example-posthog) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-prisma) · [Sanity →](https://github.com/Billy775326/frontend-md/wiki/Example-sanity)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/prisma.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L445) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-prisma)
