**Notion · 共享文档大纲整理**

**Organize a shared outline**　Preview the entire subtree before changing indentation. Show the resulting path and keep both child blocks in their original order on undo. 缩进前预览整棵子树，改变层级时保留两个子块，撤销后回原位置。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　将发布计划放到规划之下，再移回来。哪两项内容应该始终跟着发布计划？

<a name="example-notion"></a>

**Same action · 同一步操作**　`Indent launch` → `Nested under planning`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png" width="49%" align="top" alt="Notion · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png" width="49%" align="top" alt="Notion · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png" width="100%" align="top" alt="Notion · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png" width="100%" align="top" alt="Notion · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-notion)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Project handbook**
>
> Organize the launch checklist inside the planning section.

**Base example · 基础示例**　`Indent launch` → `Nested under planning`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
01 Planning
↳ Launch
ChecklistRollout dates
Undo indent
Nested under planning
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/notion/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/notion-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L120)

**Visual reference · 视觉参考**　Illustrative note motifs and an assertive navy opening establish a hierarchy of blocks.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　文档块聚焦后显示操作，移动时预览层级，撤销保留整棵子树。

**Same action · 同一步操作**　`Indent launch` → `Nested under planning`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Planning
Launch
2 child blocks
Preview hierarchy
01 Planning
↳ Launch
ChecklistRollout dates
Undo indent
Nested under planning
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/notion/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/notion-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L145)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A document owner nesting a launch plan needs to move its children as one subtree.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#notion`

Reset before each trial. Keep the steps within a trial together. Open **Document outline** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Document outline**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先预览层级，缩进发布计划，再撤销，核对子项顺序。

`Preview hierarchy` → `Indent launch` → `Undo indent`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L93)

**Separate trial · 重置后另试**

**UX.md**　`Preview hierarchy` → `Planning / Launch`　·　Undo / 返回　`Close hierarchy`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close hierarchy
Proposed
Planning / Launch
  01 Checklist
  02 Rollout dates
01 Planning
02 Launch
ChecklistRollout dates
Indent launch
Two top-level sections
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Show the destination parent beside a moving block. For a nested document, prevent choosing one of its descendants as the new parent.

移动时预览目标父级，禁止把块移入自己的子树。

Keep editing actions local to the focused block. Show indentation and a destination preview for moves.

**Trade-off · 取舍**　An always-visible toolbar on every block breaks reading continuity.

**Check in your project · 项目验收**　Indent a heading with children and undo. The subtree returns to its original position.

**Study prompt · 用户验证**　In a file tree preserve descendants and their relative paths. Ask which items moved and which stayed at root.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← monday.com](https://github.com/Billy775326/frontend-md/wiki/Example-monday) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-notion) · [Resend →](https://github.com/Billy775326/frontend-md/wiki/Example-resend)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/notion.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L565) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-notion)
