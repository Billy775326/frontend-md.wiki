[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Perplexity · 回答引用核验

**Check answer citations**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/perplexity/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L141) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L202)

## DESIGN.md

**Visual reference · 视觉参考**　Teal-black text, subtle translucent dividers and a quiet rail keep the answer in the foreground.

The main task comes first. **Reading list** follows below. 主任务在上，相关资料在页面下方。

[![Perplexity · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/perplexity/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L298)

**UX.md**　`[1] Daylight` → `Source 01`　·　Undo / 返回　`Return to daylight`

Attach each source to the exact clause it supports. Highlight that clause when evidence opens, and return focus to the citation when dismissed. 让两条主张各自带出处，展开后标记对应语句，关闭来源时焦点回到原引用。

[![Perplexity · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#perplexity`

`[2] Leaf pigments` → `Source 02`

Reset the UX version before trying the second image. **UX.md**　`[1] Daylight` → `Source 01`　·　Undo / 返回　`Return to daylight`

切换到第二版并重置，再按上面的操作复现右图。打开 **Reading list**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Tie each claim to a numbered source. Open evidence alongside the passage or in a returnable sheet on phones.

细分隔线让正文优先，逐条主张绑定来源，收起证据后聚焦原引用。

**Trade-off · 取舍**　A bibliography alone forces readers to reconstruct which source supports a claim.

**Check in your project · 项目验收**　Open the second source of a claim and close it. Focus returns to that exact citation.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/perplexity.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← OpenCode AI](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Replicate →](https://github.com/Billy775326/frontend-md/wiki/Example-replicate)
