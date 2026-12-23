[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Notion · 共享文档大纲整理

**Organize a shared outline**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/notion-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/notion/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L120)

[![Notion · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png)

**Visual reference · 视觉参考**　Illustrative note motifs and an assertive navy opening establish a hierarchy of blocks.

## DESIGN.md + UX.md

Preview the entire subtree before changing indentation. Show the resulting path and keep both child blocks in their original order on undo. 缩进前预览整棵子树，改变层级时保留两个子块，撤销后回原位置。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/notion-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/notion/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L145)

[![Notion · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#notion`

Choose a version and reset before each action. Open **Document outline** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Document outline**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep editing actions local to the focused block. Show indentation and a destination preview for moves.

文档块聚焦后显示操作，移动时预览层级，撤销保留整棵子树。

**Trade-off · 取舍**　An always-visible toolbar on every block breaks reading continuity.

**Check in your project · 项目验收**　Indent a heading with children and undo. The subtree returns to its original position.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/notion.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L565) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← monday.com](https://github.com/Billy775326/frontend-md/wiki/Example-monday) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Resend →](https://github.com/Billy775326/frontend-md/wiki/Example-resend)
