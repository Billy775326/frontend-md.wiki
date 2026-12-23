[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Perplexity · 回答引用核验

**Check answer citations**

**给参与者的任务**　叶子变黄的解释来自哪份材料？请把支持色素变化的依据与日照变化的依据分开。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A student writing about leaf color needs to distinguish the claim about light from the claim about pigments.

**体验目标**　细分隔线让正文优先，逐条主张绑定来源，收起证据后聚焦原引用。

Both images show the result of **[2] Leaf pigments**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Why do leaves change color?**
>
> A short guide to the pigments behind autumn foliage.

**Base example · 基础示例**　`[2] Leaf pigments` → `Source 02`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
As daylight shortens, chlorophyll breaks down and yellow pigments become easier to see.
Botany
Return to citation
Source 02 · Leaf pigments
Field handbook, p. 18 · Carotenoids remain visible as the green fades.
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/perplexity-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/perplexity/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L171)

[![Perplexity · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png)

**Visual reference · 视觉参考**　Teal-black text, subtle translucent dividers and a quiet rail keep the answer in the foreground.

## DESIGN.md + UX.md

Attach each source to the exact clause it supports. Highlight that clause when evidence opens, and return focus to the citation when dismissed. 让两条主张各自带出处，展开后标记对应语句，关闭来源时焦点回到原引用。

**Same action · 同一步操作**　`[2] Leaf pigments` → `Source 02`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Reading claim 2 of 2 · Pigments in the leaf
As daylight shortens, chlorophyll breaks down and yellow pigments become easier to see.
[1] Daylight
Return to citation
Source 02 · Leaf pigments
Field handbook, p. 18 · Carotenoids remain visible as the green fades.
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/perplexity-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/perplexity/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L259)

[![Perplexity · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#perplexity`

Reset before each trial. Keep the steps within a trial together. Open **Reading list** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Reading list**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　打开第二条证据，再核对第一条，收起后回到色素引用。

`[2] Leaf pigments` → `[1] Daylight` → `Return to daylight` → `Return to citation`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L155)

**Separate trial · 重置后另试**

**UX.md**　`[1] Daylight` → `Source 01`　·　Undo / 返回　`Return to daylight`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
As daylight shortens, chlorophyll breaks down and yellow pigments become easier to see.
Return to daylight
[2] Leaf pigments
Source 01 · Seasons
The length of daylight changes as winter approaches.
0
~~~

</details>

## Review · 设计评审

Tie each claim to a numbered source. Open evidence alongside the passage or in a returnable sheet on phones.

**Trade-off · 取舍**　A bibliography alone forces readers to reconstruct which source supports a claim.

**Check in your project · 项目验收**　Open the second source of a claim and close it. Focus returns to that exact citation.

**Study prompt · 用户验证**　For a fact check bind each source to the exact clause. Ask the student to identify which source supports yellow pigments.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/perplexity.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L141) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← OpenCode AI](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Replicate →](https://github.com/Billy775326/frontend-md/wiki/Example-replicate)
