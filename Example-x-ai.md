**xAI · 模型版本变更阅读**

**Read model release notes**　Put a parser check directly below the response sample. Re-evaluate the same string client on each release so a breaking shape is easy to spot. 切换版本时拿同一旧客户端检查返回值，指出从字符串变成对象的具体影响。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　现有客户端只接受字符串。能否原样升级？请用返回内容解释判断。

<a name="example-x-ai"></a>

**Same action · 同一步操作**　`v2.1` → `March 18`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design.png" width="49%" align="top" alt="xAI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design-ux.png" width="49%" align="top" alt="xAI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design.png" width="100%" align="top" alt="xAI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design-ux.png" width="100%" align="top" alt="xAI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-x-ai)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Model releases**
>
> Review the output format before updating a client integration.

**Base example · 基础示例**　`v2.1` → `March 18`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
v2.0
v2.1
March 18 · Stable
Structured replies
The response now includes a typed result. Check clients that expect plain text.
{"result":{"text":"hello"}}
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/x.ai/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/x.ai-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L247)

**Visual reference · 视觉参考**　Outlined light pills sit on near-black pages with sparse dusk accents and geometric headings.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色页面用描边选项切换版本，兼容性说明紧跟变化项，便于核对迁移影响。

**Same action · 同一步操作**　`v2.1` → `March 18`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
v2.0
v2.1
March 18 · Stable
Structured replies
The response now includes a typed result. Check clients that expect plain text.
{"result":{"text":"hello"}}
Read response as
Plain string
result.text
Type mismatch · object returned
Test string client
Web + desktop · Shared parser
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/x.ai/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/x.ai-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L372)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A client maintainer needs to know whether a string parser can survive an API upgrade.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#x.ai`

Reset before each trial. Keep the steps within a trial together. Open **Migration notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Migration notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　在旧版试跑字符串客户端，切换新版核对结构化返回，再切回旧版。

`Test string client` → `v2.1` → `v2.0`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L212)

**Separate trial · 重置后另试**

**UX.md**　`Test string client` → `String accepted`　·　Undo / 返回　`Close client check`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
v2.0
v2.1
January 12 · Stable
Text replies
Response format · string
hello
Close client check
String accepted
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Switching views · 同级视图切换](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/tabs.md)　Keep the version outline and migration notes in one reading order. Comparing two breaking changes warrants a side-by-side diff with both version names.

切版本就近看迁移说明，跨版本核对改用双列差异。

Use a version selector above a compact change summary. Put compatibility notes beside the affected feature and link to the prior version.

**Trade-off · 取舍**　A separate promotional page per version obscures migration differences.

**Check in your project · 项目验收**　Switch versions on a narrow screen. The release date, selected version and relevant changes update together.

**Study prompt · 用户验证**　In an event schema migration use a representative consumer. Ask which field breaks parsing before approving the upgrade.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← VoltAgent](https://github.com/Billy775326/frontend-md/wiki/Example-voltagent) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-x-ai)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/x.ai.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L189) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-x-ai)
