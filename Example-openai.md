[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# OpenAI · 研究发布归档

**Browse a publication archive**

**给参与者的任务**　从去年的报告中找一篇水资源文章，读完回到同一批报告。你还需要重新找年份吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A returning policy reader wants to open a water report without losing the year and format they used to find it.

**体验目标**　大图突出重点发布，其余按日期归档，从文章返回时恢复年份与筛选。

Both images show the result of **Reports only**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Research archive**
>
> A collection of field reports and essays about cities and the environment.

**Base example · 基础示例**　`Reports only` → `1 report`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
2025
All formats
Research
Water and cities
Report · April 2025
1 report · 2025
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/openai-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/openai/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L146)

[![OpenAI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png)

**Visual reference · 视觉参考**　Large imagery punctuates monochrome editorial pages. Pale utility surfaces keep secondary choices quiet.

## DESIGN.md + UX.md

Let the feature open in reading order without losing the archive query. Returning from the report should restore year and format. 在归档页打开报告摘要，返回时保留年份和格式筛选。

**Same action · 同一步操作**　`Reports only` → `1 report`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Archive selection · Research / Reports / 2025
2025
All formats
Research
Water and cities
Report · April 2025
1 report · 2025
Read Water and cities
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/openai-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/openai/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L227)

[![OpenAI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#openai`

Reset before each trial. Keep the steps within a trial together. Open **In this edition** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **In this edition**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　只看报告，阅读水资源文章，回到档案核对年份和条数，再取消筛选。

`Reports only` → `Read Water and cities` → `Back to archive` → `All formats`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L132)

**Separate trial · 重置后另试**

**UX.md**　`Read Water and cities` → `How small districts share a river`　·　Undo / 返回　`Back to archive`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Back to archive
2025 · All formats
Water and cities
How small districts share a river
Report · Methods and data appendix
~~~

</details>

## Review · 设计评审

Feature one release, then offer a dated index filtered by subject and content type. Keep the active year when returning from an article.

**Trade-off · 取舍**　An image-only masonry layout makes chronological lookup slow.

**Check in your project · 项目验收**　Find an older report with two filters and navigate back. The same year, filters and article link are restored.

**Study prompt · 用户验证**　For a conference archive preserve the session track as well as year. Count repeated filtering on return.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/openai.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L125) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Ollama](https://github.com/Billy775326/frontend-md/wiki/Example-ollama) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [OpenCode AI →](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai)
