[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Webflow · 站点发布检查

**Check a site before publishing**

**给参与者的任务**　正在写图片说明时先解决标题问题。回来说明还剩哪些发布障碍，图注是否还在。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A publisher needs to fix the title while keeping separate caption and footer problems visible.

**体验目标**　深色边栏列出阻塞项，点击定位白色预览中的元素，修复后保留其他问题。

Both images show the result of **Fix missing title**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Preflight review**
>
> Check a landing page before publishing the new collection.

**Base example · 基础示例**　`Fix missing title` → `2 blockers left`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Open house
2 blockers left
01 · Missing image caption
02 · Title fixed
03 · Broken footer link
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/webflow-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/webflow/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L105)

[![Webflow · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png)

**Visual reference · 视觉参考**　Dark framing contrasts with a white working area and a restrained spectral accent.

## DESIGN.md + UX.md

Let the caption blocker open its exact field in context. Retain the caption draft when fixing the independent title issue. 从缺失说明定位到图片文本框，修复页面标题时不丢还未提交的说明。

**Same action · 同一步操作**　`Fix missing title` → `2 blockers left`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Checks resolved
1 / 3
two blockers remain
Open house
2 blockers left
01 · Missing image caption
02 · Title fixed
03 · Broken footer link
Inspect image 01
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/webflow-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/webflow/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L105)

[![Webflow · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#webflow`

Reset before each trial. Keep the steps within a trial together. Open **Release checklist** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release checklist**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先定位图注问题，修复标题，确认仍有两个阻塞项，再关掉图注编辑。

`Inspect image 01` → `Fix missing title` → `Close image field`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L86)

**Separate trial · 重置后另试**

**UX.md**　`Inspect image 01` → `Caption for image 01`　·　Undo / 返回　`Close image field`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Untitled
3 publication blockers
01 · Missing image caption
Fix missing title
03 · Broken footer link
Close image field
Caption for image 01 ·
Draft · Caption still pending
~~~

</details>

## Review · 设计评审

Keep the preview white and group outstanding issues in the surrounding frame. Link each issue to its exact element.

**Trade-off · 取舍**　One unexplained disabled publish button hides the next useful action.

**Check in your project · 项目验收**　Fix the second of three problems and verify the panel retains the other two and current page.

**Study prompt · 用户验证**　For accessibility review keep issue identifiers stable when the list shrinks. Ask which two checks still block publishing.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/webflow.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L669) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Sketch](https://github.com/Billy775326/frontend-md/wiki/Example-sketch) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)
