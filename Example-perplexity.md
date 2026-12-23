[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Perplexity · 回答引用核验

**Check answer citations**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/perplexity-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/perplexity/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L259)

[![Perplexity · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#perplexity`

Choose a version and reset before each action. Open **Reading list** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Reading list**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Tie each claim to a numbered source. Open evidence alongside the passage or in a returnable sheet on phones.

细分隔线让正文优先，逐条主张绑定来源，收起证据后聚焦原引用。

**Trade-off · 取舍**　A bibliography alone forces readers to reconstruct which source supports a claim.

**Check in your project · 项目验收**　Open the second source of a claim and close it. Focus returns to that exact citation.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/perplexity.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L141) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← OpenCode AI](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Replicate →](https://github.com/Billy775326/frontend-md/wiki/Example-replicate)
