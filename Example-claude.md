**Claude · 长文协作修改**

**Revise a long draft**　Show how each edit changes the length and the narrator’s “we”. Let the author read their own wording in context before it enters the download. 在原段落中对照字数和人称，试读自己的改写。下载只包含已确认的修改，撤销只影响所选句。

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
Writing projects
Editorial brief
Download draft
PERSONAL ESSAY　 /　 DRAFT 04
Letters from the coast
327 words in draft
·
2 min read
1 of 2 reviewed
Suggestions below the draft
The first boat left before the gulls began to call. We stood at the rail with a blue envelope between us, taking turns to hold it when the wind came up.
We crossed at dawn. [1] We saw the last light on the pier. [2]
By noon the harbor was quiet again. At the post office, a woman in a green cardigan was pinning a tide table to the wall. She read the name on the envelope twice and took a pencil from behind her ear.
“You’ll want the house with the red gate,” she said. “The number on here belongs to the old road.” She drew us a map on the back of a receipt. There were three turns and, at the edge of the paper, a small, careful drawing of a dog.
We had spent most of the crossing trying to remember the name of that dog. In the photographs our father sent home, it was always halfway out of the frame. A tail beside the woodpile. An ear above a pair of muddy boots.
The red gate was open. A man was kneeling in the garden, tying the beans to a line of bamboo stakes. When he saw the envelope he wiped his hands on his trousers and asked if we had come on the first boat.
He took us around the back of the house, where a row of coffee tins stood on a shelf above the stove. Each one held a summer’s worth of letters. We recognized the slant of our mother’s handwriting before he lifted the first bundle out.
For a while the three of us sat at the kitchen table sorting the envelopes by their stamps. The man read the dates aloud. We put the blue one at the end of the row.
On the way down to the harbor, we stopped at the post office to give the woman her map back. The dog, she told us, had been called June.
Suggested revisions
Suggestion 1
Revision accepted
Back to text
We crossed at dawn.
Undo decision 1
Suggestion 2
Pending
Back to text
Original
We saw the last light on the pier.
Suggested
The last light faded from the pier.
Consider a shift away from the first-person voice.
Accept second edit
Keep second original
Rewrite
Downloads include the current draft only.
Go to pending edit
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/claude/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/claude-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/claude.js#L1)

**Visual reference · 视觉参考**　Cream and serif headings favor reading. Coral stands out against the darker embedded examples.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　作者能发现第二条建议改变了叙述人称，在上下文里试读自己的改写，并在下载前说清楚哪一版会交稿。

**Same action · 同一步操作**　`Accept revision` → `Revision accepted`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Claude
Writing projects
Editorial brief
Download draft
PERSONAL ESSAY　 /　 DRAFT 04
Letters from the coast
327 words in draft
·
2 min read
1 of 2 reviewed
Read revised paragraph
Shorten the crossing. Keep “we” as the narrator.
The first boat left before the gulls began to call. We stood at the rail with a blue envelope between us, taking turns to hold it when the wind came up.
Suggestion 1
Revision accepted
We crossed at dawn.
Undo decision 1
Next pending edit
We saw the last light on the pier.
Suggestion 2
Voice change
By noon the harbor was quiet again. At the post office, a woman in a green cardigan was pinning a tide table to the wall. She read the name on the envelope twice and took a pencil from behind her ear.
“You’ll want the house with the red gate,” she said. “The number on here belongs to the old road.” She drew us a map on the back of a receipt. There were three turns and, at the edge of the paper, a small, careful drawing of a dog.
We had spent most of the crossing trying to remember the name of that dog. In the photographs our father sent home, it was always halfway out of the frame. A tail beside the woodpile. An ear above a pair of muddy boots.
The red gate was open. A man was kneeling in the garden, tying the beans to a line of bamboo stakes. When he saw the envelope he wiped his hands on his trousers and asked if we had come on the first boat.
He took us around the back of the house, where a row of coffee tins stood on a shelf above the stove. Each one held a summer’s worth of letters. We recognized the slant of our mother’s handwriting before he lifted the first bundle out.
For a while the three of us sat at the kitchen table sorting the envelopes by their stamps. The man read the dates aloud. We put the blue one at the end of the row.
On the way down to the harbor, we stopped at the post office to give the woman her map back. The dog, she told us, had been called June.
Downloads include the current draft only.
Go to pending edit
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/claude/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/claude-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/claude.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　Shorten the crossing sentence. Try a new ending for the paragraph, compare it with the current draft, then download only the wording you chose.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#claude`

Reset before each trial. Keep the steps within a trial together. Open **Editorial brief** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Editorial brief**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　采纳第一处，第二处改写为「We watched the light fade.」。在 Try in paragraph 里对照 Current draft 和 With suggestions。确认改写后再撤销第二处，下载检查第一处是否保留。

**Separate trial · 重置后另试**

**UX.md**　`Read revised paragraph` → `Reading preview`　·　Undo / 返回　`Show revision marks`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Claude
Writing projects
Editorial brief
Download draft
PERSONAL ESSAY　 /　 DRAFT 04
Letters from the coast
332 words in draft
·
2 min read
Reading preview · 0 of 2 reviewed
Show revision marks
Preview only. Downloads use your current draft.
The first boat left before the gulls began to call. We stood at the rail with a blue envelope between us, taking turns to hold it when the wind came up.
Original
Current draft
With suggestions
We crossed at dawn. The last light faded from the pier.
Includes pending edits · 11 words (-6 vs. draft) · Check the “we” voice
By noon the harbor was quiet again. At the post office, a woman in a green cardigan was pinning a tide table to the wall. She read the name on the envelope twice and took a pencil from behind her ear.
“You’ll want the house with the red gate,” she said. “The number on here belongs to the old road.” She drew us a map on the back of a receipt. There were three turns and, at the edge of the paper, a small, careful drawing of a dog.
We had spent most of the crossing trying to remember the name of that dog. In the photographs our father sent home, it was always halfway out of the frame. A tail beside the woodpile. An ear above a pair of muddy boots.
The red gate was open. A man was kneeling in the garden, tying the beans to a line of bamboo stakes. When he saw the envelope he wiped his hands on his trousers and asked if we had come on the first boat.
He took us around the back of the house, where a row of coffee tins stood on a shelf above the stove. Each one held a summer’s worth of letters. We recognized the slant of our mother’s handwriting before he lifted the first bundle out.
For a while the three of us sat at the kitchen table sorting the envelopes by their stamps. The man read the dates aloud. We put the blue one at the end of the row.
On the way down to the harbor, we stopped at the post office to give the woman her map back. The dog, she told us, had been called June.
Downloads include the current draft only.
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
