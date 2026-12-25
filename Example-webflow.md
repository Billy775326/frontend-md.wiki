**Webflow · 站点发布检查**

**Check a site before publishing**　Let the caption blocker open its exact field in context. Retain the caption draft when fixing the independent title issue. 从缺失说明定位到图片文本框，修复页面标题时不丢还未提交的说明。

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　正在写图片说明时先解决标题问题。回来说明还剩哪些发布障碍，图注是否还在。

<a name="example-webflow"></a>

**Same action · 同一步操作**　`Fix missing title` → `2 blockers left`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png" width="49%" align="top" alt="Webflow · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png" width="49%" align="top" alt="Webflow · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png" width="100%" align="top" alt="Webflow · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png" width="100%" align="top" alt="Webflow · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-webflow)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/webflow/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/webflow-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L105)

**Visual reference · 视觉参考**　Dark framing contrasts with a white working area and a restrained spectral accent.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色边栏列出阻塞项，点击定位白色预览中的元素，修复后保留其他问题。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/webflow/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/webflow-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L105)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A publisher needs to fix the title while keeping separate caption and footer problems visible.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#webflow`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Workspace navigation · 工作区导航](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/sidebar.md)　Keep the blocker list beside the white preview while navigating multiple faults. A single field error belongs at its input. Return to the next unresolved element after a fix.

多处发布阻塞可用边栏逐项定位，单个字段错误留在原位。

Keep the preview white and group outstanding issues in the surrounding frame. Link each issue to its exact element.

**Trade-off · 取舍**　One unexplained disabled publish button hides the next useful action.

**Check in your project · 项目验收**　Fix the second of three problems and verify the panel retains the other two and current page.

**Study prompt · 用户验证**　For accessibility review keep issue identifiers stable when the list shrinks. Ask which two checks still block publishing.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Sketch](https://github.com/Billy775326/frontend-md/wiki/Example-sketch) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#user-content-example-webflow)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/webflow.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L669) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-webflow)
