[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# LangChain · 智能体执行追踪

**Trace an agent run**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/langchain-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/langchain/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L110)

[![LangChain · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png)

**Visual reference · 视觉参考**　An ice-blue graph and timeline stand out on near-black surfaces. Mono labels carry technical identities.

## DESIGN.md + UX.md

Bind each trace node to its measured duration. Show the three calls on one scale with the selected span and parent still identifiable. 三次同名搜索用统一时间尺度比较，选中节点后沿父调用查看输入与结果。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/langchain-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/langchain/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L176)

[![LangChain · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#langchain`

Choose a version and reset before each action. Open **Run details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Run details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Link graph nodes to timed steps. Selecting one step should reveal its input, output and parent span without replacing the trace.

深色节点图联动时间线，按调用标识定位重复步骤，保留父级上下文。

**Trade-off · 取舍**　A graph alone makes repeated calls to the same tool difficult to distinguish.

**Check in your project · 项目验收**　Select the second of three calls with identical names. Graph, time and details all identify the same span.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/langchain.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L85) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Jobright](https://github.com/Billy775326/frontend-md/wiki/Example-jobright) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Midjourney →](https://github.com/Billy775326/frontend-md/wiki/Example-midjourney)
