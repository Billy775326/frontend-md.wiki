**GitHub · 问题讨论追踪**

**Follow an issue thread**　Keep the parent question in the timeline when jumping to the last reply. Unfold only this thread and mark the destination. 从讨论串直达最后一条回复，自动展开父级并标记落点，返回后恢复原展开状态。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　有人分享了 Jo 的验证结果。她验证的是谁提出的问题，前一个回复做了什么修改？

<a name="example-github"></a>

**Same action · 同一步操作**　`Reveal 2 replies` → `Comment 18`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png" width="49%" align="top" alt="GitHub · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png" width="49%" align="top" alt="GitHub · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png" width="100%" align="top" alt="GitHub · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png" width="100%" align="top" alt="GitHub · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-github)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Issue #62 · Keyboard support**
>
> Follow the accessibility discussion on the task list.

**Base example · 基础示例**　`Reveal 2 replies` → `Comment 18`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Mira · Maintainer
Can we keep the focus on the same row?
Collapse resolved thread
Comment 17 · Eli
Restored focus by record ID.
Comment 18 · Jo
Verified in the filtered list.
Next topic · Narrow layouts
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/github/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/github-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L34)

**Visual reference · 视觉参考**　Fine grid lines frame both bright and dark sections without heavy containers.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　细线组织讨论时间轴，直达已折叠回复时展开上下文，避免多层滚动。

**Same action · 同一步操作**　`Reveal 2 replies` → `Comment 18`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Mira · question
Eli · change
Jo · verification
Jump to Jo
Mira · Maintainer
Can we keep the focus on the same row?
Collapse resolved thread
Comment 17 · Eli
Restored focus by record ID.
Comment 18 · Jo
Verified in the filtered list.
Next topic · Narrow layouts
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/github/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/github-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L55)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A maintainer arriving through a link needs to understand what Jo verified in a resolved thread.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#github`

Reset before each trial. Keep the steps within a trial together. Open **Issue details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Issue details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　展开回复，跳至 Jo，返回讨论并折叠，确认父问题仍在。

`Reveal 2 replies` → `Jump to Jo` → `Return to thread` → `Collapse resolved thread`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L32)

**Separate trial · 重置后另试**

**UX.md**　`Jump to Jo` → `Linked reply`　·　Undo / 返回　`Return to thread`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Return to thread
Mira · Maintainer
Can we keep the focus on the same row?
Comment 17 · Eli
Restored focus by record ID.
Linked reply · Comment 18 · Jo
Verified in the filtered list.
Next topic · Narrow layouts
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Return to an item · 原位返回](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/return.md)　Open only ancestors of the linked reply in the thin timeline. A deleted parent needs a stable placeholder so the deep link still makes sense.

深链只展开目标回复的祖先，父帖删除保留定位标记。

Align comments along one timeline. Link directly to a comment and collapse resolved tangents in place.

**Trade-off · 取舍**　Independent cards with their own scrolling fragment the conversation.

**Check in your project · 项目验收**　Open a link inside a collapsed discussion. Reveal the target and retain surrounding replies.

**Study prompt · 用户验证**　In a design review retain the linked annotation and parent frame. Ask which row was tested and who confirmed it.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Expo](https://github.com/Billy775326/frontend-md/wiki/Example-expo) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-github) · [GitLab →](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/github.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L221) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-github)
