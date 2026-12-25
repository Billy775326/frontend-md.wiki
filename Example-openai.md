**OpenAI · 研究发布归档**

**Browse a publication archive**　Let the feature open in reading order without losing the archive query. Returning from the report should restore year and format. 在归档页打开报告摘要，返回时保留年份和格式筛选。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　从去年的报告中找一篇水资源文章，读完回到同一批报告。你还需要重新找年份吗？

<a name="example-openai"></a>

**Same action · 同一步操作**　`Reports only` → `1 report`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png" width="49%" align="top" alt="OpenAI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png" width="49%" align="top" alt="OpenAI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png" width="100%" align="top" alt="OpenAI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png" width="100%" align="top" alt="OpenAI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-openai)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/openai/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/openai-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L146)

**Visual reference · 视觉参考**　Large imagery punctuates monochrome editorial pages. Pale utility surfaces keep secondary choices quiet.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　大图突出重点发布，其余按日期归档，从文章返回时恢复年份与筛选。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/openai/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/openai-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L227)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A returning policy reader wants to open a water report without losing the year and format they used to find it.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#openai`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Return to an item · 原位返回](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/return.md)　Return from the feature image to its archive year and active filters. A permanent citation needs a dated article link independent of that browsing state.

浏览返回原年份与筛选，引用使用文章固定链接。

Feature one release, then offer a dated index filtered by subject and content type. Keep the active year when returning from an article.

**Trade-off · 取舍**　An image-only masonry layout makes chronological lookup slow.

**Check in your project · 项目验收**　Find an older report with two filters and navigate back. The same year, filters and article link are restored.

**Study prompt · 用户验证**　For a conference archive preserve the session track as well as year. Count repeated filtering on return.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Ollama](https://github.com/Billy775326/frontend-md/wiki/Example-ollama) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-openai) · [OpenCode AI →](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/openai.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L125) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-openai)
