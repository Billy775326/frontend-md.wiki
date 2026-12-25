**Claude · 长文协作修改**

**Revise a long draft**　Give the editor a clean reading pass between reviewing the diff and accepting it. Protect both surrounding sentences and keep undo within the passage. 在原段落里切换修订标记和连读预览。通读不等于采纳，采纳后仍可撤回。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　把渡海那句写短一些，但让叙述者始终是“我们”。如果对第二处反悔，第一处会怎样？

<a name="example-claude"></a>

**Same action · 同一步操作**　`Accept revision` → `Revision accepted`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png" width="49%" align="top" alt="Claude · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png" width="49%" align="top" alt="Claude · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png" width="100%" align="top" alt="Claude · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png" width="100%" align="top" alt="Claude · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-claude)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Letters from the coast**
>
> Polish a short passage while keeping the narrator’s first-person voice.

**Base example · 基础示例**　`Accept revision` → `Revision accepted`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Claude
Writing　 /　 Coast
Editorial brief
DRAFT 04　 /　 PERSONAL ESSAY
Letters from the coast
1 of 2 reviewed
The first boat left before the gulls began to call.
We crossed at dawn. We saw the last light on the pier.
By noon the harbor was quiet again.
Suggestion 1
Revision accepted
We crossed at dawn.
Undo decision 1
Suggestion 2
Pending
We saw the last light on the pier. The last light faded from the pier.
Consider a shift away from the first-person voice.
Accept second edit
Keep second original
Editorial note　/　Keep the narrator’s voice.
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/claude/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/claude-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/claude.js#L1)

**Visual reference · 视觉参考**　Cream and serif headings favor reading. Coral stands out against the darker embedded examples.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　作者掌握最后决定权。能看懂建议为什么出现、哪些文字已生效、哪些还可以单独撤销。

**Same action · 同一步操作**　`Accept revision` → `Revision accepted`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Claude
Writing　 /　 Coast
Editorial brief
DRAFT 04　 /　 PERSONAL ESSAY
Letters from the coast
1 of 2 reviewed
Read revised paragraph
The first boat left before the gulls began to call.
Suggestion 1
Revision accepted
We crossed at dawn.
Undo decision 1
We saw the last light on the pier. Suggestion 2
By noon the harbor was quiet again.
Editorial note　/　Keep the narrator’s voice.
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/claude/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/claude-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/claude.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　Read the draft, accept the first edit and decline the second. Undo just the second decision, then check the proposed wording in the reading preview.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#claude`

Reset before each trial. Keep the steps within a trial together. Open **Editorial brief** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Editorial brief**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　通读预览后返回，确认尚未采纳。接受第一条、保留第二条原文，再撤销第二次决定。整个过程不应改变首尾句。

**Separate trial · 重置后另试**

**UX.md**　`Read revised paragraph` → `Reading preview`　·　Undo / 返回　`Show revision marks`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Claude
Writing　 /　 Coast
Editorial brief
DRAFT 04　 /　 PERSONAL ESSAY
Letters from the coast
Reading preview · 0 of 2 reviewed
Show revision marks
The first boat left before the gulls began to call.
We crossed at dawn. The last light faded from the pier.
By noon the harbor was quiet again.
Includes pending suggestions. Your decisions are unchanged.
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Let a writer audition one change against the surrounding serif paragraph. Move to a revision history when overlapping edits make an individual undo ambiguous.

段内试读、逐条撤销。多处修改重叠时改用版本对照。

Keep prose in a single column and reveal a before-and-after view for a selected passage. Reserve coral for accepting the revision.

**Trade-off · 取舍**　An accept button on every paragraph distracts from the argument.

**Check in your project · 项目验收**　Reject the second suggestion and verify the first accepted change survives and the cursor returns to the passage.

**Study prompt · 用户验证**　Ask a writer to make the passage shorter while retaining first-person narration. Have them predict what remains after leaving preview and undoing their second choice. Check their final text, uncertainty about authorship and unintended changes. The simulation does not save to a server.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Character.AI](https://github.com/Billy775326/frontend-md/wiki/Example-character) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-claude) · [Cohere →](https://github.com/Billy775326/frontend-md/wiki/Example-cohere)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/claude.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L29) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-claude)
