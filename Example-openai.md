[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# OpenAI · 研究发布归档

**Browse a publication archive**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/openai/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L125) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L177)

## DESIGN.md

**Visual reference · 视觉参考**　Large imagery punctuates monochrome editorial pages. Pale utility surfaces keep secondary choices quiet.

The main task comes first. **In this edition** follows below. 主任务在上，相关资料在页面下方。

[![OpenAI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/openai/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L266)

**UX.md**　`Read Water and cities` → `How small districts share a river`　·　Undo / 返回　`Back to archive`

Let the feature open in reading order without losing the archive query. Returning from the report should restore year and format. 在归档页打开报告摘要，返回时保留年份和格式筛选。

[![OpenAI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#openai`

`Reports only` → `1 report`

Reset the UX version before trying the second image. **UX.md**　`Read Water and cities` → `How small districts share a river`　·　Undo / 返回　`Back to archive`

切换到第二版并重置，再按上面的操作复现右图。打开 **In this edition**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Feature one release, then offer a dated index filtered by subject and content type. Keep the active year when returning from an article.

大图突出重点发布，其余按日期归档，从文章返回时恢复年份与筛选。

**Trade-off · 取舍**　An image-only masonry layout makes chronological lookup slow.

**Check in your project · 项目验收**　Find an older report with two filters and navigate back. The same year, filters and article link are restored.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/openai.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Ollama](https://github.com/Billy775326/frontend-md/wiki/Example-ollama) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [OpenCode AI →](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai)
