**Perplexity · 回答引用核验**

**Check answer citations**　Attach each source to the exact clause it supports. Highlight that clause when evidence opens, and return focus to the citation when dismissed. 让两条主张各自带出处，展开后标记对应语句，关闭来源时焦点回到原引用。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　叶子变黄的解释来自哪份材料？请把支持色素变化的依据与日照变化的依据分开。

<a name="example-perplexity"></a>

**Same action · 同一步操作**　`[2] Leaf pigments` → `Source 02`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png" width="49%" align="top" alt="Perplexity · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png" width="49%" align="top" alt="Perplexity · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png" width="100%" align="top" alt="Perplexity · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png" width="100%" align="top" alt="Perplexity · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-perplexity)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/perplexity/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/perplexity-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L171)

**Visual reference · 视觉参考**　Teal-black text, subtle translucent dividers and a quiet rail keep the answer in the foreground.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　细分隔线让正文优先，逐条主张绑定来源，收起证据后聚焦原引用。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/perplexity/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/perplexity-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L259)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A student writing about leaf color needs to distinguish the claim about light from the claim about pigments.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#perplexity`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Reading in context · 连续阅读](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/reading.md)　Keep source numbers beside each assertion across line wraps. If sources disagree, expose both excerpts under the claim before collapsing them.

引文跟随主张换行，来源冲突时并列呈现分歧。

Tie each claim to a numbered source. Open evidence alongside the passage or in a returnable sheet on phones.

**Trade-off · 取舍**　A bibliography alone forces readers to reconstruct which source supports a claim.

**Check in your project · 项目验收**　Open the second source of a claim and close it. Focus returns to that exact citation.

**Study prompt · 用户验证**　For a fact check bind each source to the exact clause. Ask the student to identify which source supports yellow pigments.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← OpenCode AI](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-perplexity) · [Replicate →](https://github.com/Billy775326/frontend-md/wiki/Example-replicate)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/perplexity.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L141) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-perplexity)
