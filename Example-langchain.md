**LangChain · 智能体执行追踪**

**Trace an agent run**　Bind each trace node to its measured duration. Show the three calls on one scale with the selected span and parent still identifiable. 三次同名搜索用统一时间尺度比较，选中节点后沿父调用查看输入与结果。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　三次同名搜索里，哪次拖慢了这轮规划？给出能让同事定位到同一次调用的信息。

<a name="example-langchain"></a>

**Same action · 同一步操作**　`Search 02` → `span_b2`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png" width="49%" align="top" alt="LangChain · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png" width="49%" align="top" alt="LangChain · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png" width="100%" align="top" alt="LangChain · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png" width="100%" align="top" alt="LangChain · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-langchain)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Agent trace / run 084**
>
> Follow a travel request from planning to its individual search calls.

**Base example · 基础示例**　`Search 02` → `span_b2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Planner
→
Search 01
Search 02
Search 03
Selected call
415 ms
span_b2
parent: planner_9
input: routes
hits: 3
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/langchain/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/langchain-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L79)

**Visual reference · 视觉参考**　An ice-blue graph and timeline stand out on near-black surfaces. Mono labels carry technical identities.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色节点图联动时间线，按调用标识定位重复步骤，保留父级上下文。

**Same action · 同一步操作**　`Search 02` → `span_b2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
planner_9
span_b2
415 ms
planner_9
Plot call times
Planner
→
Search 01
Search 02
Search 03
Selected call
415 ms
span_b2
parent: planner_9
input: routes
hits: 3
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/langchain/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/langchain-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L137)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An agent maintainer needs the slow invocation among three searches with the same display name.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#langchain`

Reset before each trial. Keep the steps within a trial together. Open **Run details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Run details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　展开计时，定位第二次搜索，换到第三次再回来，核对调用标识和父级。

`Plot call times` → `Search 02` → `Search 03` → `Search 02`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L75)

**Separate trial · 重置后另试**

**UX.md**　`Plot call times` → `415 ms`　·　Undo / 返回　`Collapse timings`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
planner_9
Collapse timings
Call 01
Duration
122 ms
Call 02
Duration
415 ms
Call 03
Duration
81 ms
Planner
→
Search 01
Search 02
Search 03
Selected call
122 ms
span_a1
parent: planner_9
input: cities
hits: 6
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Use the call ancestry to disambiguate repeated node names. When a trace forks, return to the selected invocation before traversing another branch.

重复节点按调用链返回，切分支前定位原调用。

Link graph nodes to timed steps. Selecting one step should reveal its input, output and parent span without replacing the trace.

**Trade-off · 取舍**　A graph alone makes repeated calls to the same tool difficult to distinguish.

**Check in your project · 项目验收**　Select the second of three calls with identical names. Graph, time and details all identify the same span.

**Study prompt · 用户验证**　A trace of database queries needs transaction IDs too. Have the maintainer quote the exact slow span and record any wrong-parent attribution.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Jobright](https://github.com/Billy775326/frontend-md/wiki/Example-jobright) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-langchain) · [Midjourney →](https://github.com/Billy775326/frontend-md/wiki/Example-midjourney)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/langchain.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L85) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-langchain)
