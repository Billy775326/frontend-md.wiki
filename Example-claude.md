[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Claude · 长文协作修改

**Revise a long draft**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Letters from the coast**
>
> Polish a short passage while keeping the narrator’s first-person voice.

**Base example · 基础示例**　`Accept revision` → `Revision accepted`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
DRAFT 04 / PASSAGE 2
The first boat left before the gulls began to call.
We crossed at dawn.
Revision accepted
Undo revision
By noon the harbor was quiet again.
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/claude-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/claude/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L19)

[![Claude · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png)

**Visual reference · 视觉参考**　Cream and serif headings favor reading. Coral stands out against the darker embedded examples.

## DESIGN.md + UX.md

Give the editor a clean reading pass between reviewing the diff and accepting it. Protect both surrounding sentences and keep undo within the passage. 在原段落里切换修订标记和连读预览。通读不等于采纳，采纳后仍可撤回。

**UX.md**　`Read revised paragraph` → `Reading preview`　·　Undo / 返回　`Show revision marks`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Reading preview
Show revision marks
The first boat left before the gulls began to call. We crossed at dawn. By noon the harbor was quiet again.
Accept revision
Pending · Only sentence 2 will change
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/claude-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/claude/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L36)

[![Claude · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#claude`

Choose a version and reset before each action. Open **Editorial brief** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Editorial brief**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep prose in a single column and reveal a before-and-after view for a selected passage. Reserve coral for accepting the revision.

暖白正文保留阅读节奏，选中段落再比较修改，珊瑚色只强调采纳。

**Trade-off · 取舍**　An accept button on every paragraph distracts from the argument.

**Check in your project · 项目验收**　Reject the second suggestion and verify the first accepted change survives and the cursor returns to the passage.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/claude.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L29) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Character.AI](https://github.com/Billy775326/frontend-md/wiki/Example-character) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Cohere →](https://github.com/Billy775326/frontend-md/wiki/Example-cohere)
