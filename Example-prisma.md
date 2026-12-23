[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Prisma · 数据模型关系查看

**Inspect model relations**

**给参与者的任务**　沿经理关系再走一层。遇到相同的模型名时，怎样判断自己是否回到了同一个人？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A developer following a self-referencing manager relation needs to return by record identity.

**体验目标**　白色卡片只展开相邻关系，自引用可逐级返回，避免无限展开。

Both images show the result of **Follow manager**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/prisma-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/prisma/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L165)

[![Prisma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png)

**Visual reference · 视觉参考**　Soft white cards on a subtle paper texture give related objects distinct boundaries.

## DESIGN.md + UX.md

Label every hop by record ID and depth. A self-reference should extend the breadcrumb by one level, with a direct return to Kai. 自引用关系按深度和记录编号逐级展开，可直接回到上一级用户。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/prisma-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/prisma/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L214)

[![Prisma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#prisma`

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

## Review · 设计评审

Show a selected model with its immediate relations. Follow a relation to the matching field and retain a breadcrumb.

**Trade-off · 取舍**　Rendering every relation at once obscures field names in a large schema.

**Check in your project · 项目验收**　Follow a self-reference twice and navigate back without growing an infinite tree.

**Study prompt · 用户验证**　In an organizational chart distinguish role from person. Ask for both IDs and watch for repeated visits to the same node.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/prisma.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L445) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← PostHog](https://github.com/Billy775326/frontend-md/wiki/Example-posthog) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Sanity →](https://github.com/Billy775326/frontend-md/wiki/Example-sanity)
