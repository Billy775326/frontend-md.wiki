[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# LangChain · 智能体执行追踪

**Trace an agent run**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/langchain/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L85) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L110)

## DESIGN.md

**Visual reference · 视觉参考**　An ice-blue graph and timeline stand out on near-black surfaces. Mono labels carry technical identities.

The main task comes first. **Run details** follows below. 主任务在上，相关资料在页面下方。

[![LangChain · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/langchain/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L176)

**UX.md**　`Plot call times` → `415 ms`　·　Undo / 返回　`Collapse timings`

Bind each trace node to its measured duration. Show the three calls on one scale with the selected span and parent still identifiable. 三次同名搜索用统一时间尺度比较，选中节点后沿父调用查看输入与结果。

[![LangChain · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#langchain`

`Search 02` → `span_b2`

Reset the UX version before trying the second image. **UX.md**　`Plot call times` → `415 ms`　·　Undo / 返回　`Collapse timings`

切换到第二版并重置，再按上面的操作复现右图。打开 **Run details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Link graph nodes to timed steps. Selecting one step should reveal its input, output and parent span without replacing the trace.

深色节点图联动时间线，按调用标识定位重复步骤，保留父级上下文。

**Trade-off · 取舍**　A graph alone makes repeated calls to the same tool difficult to distinguish.

**Check in your project · 项目验收**　Select the second of three calls with identical names. Graph, time and details all identify the same span.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/langchain.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Jobright](https://github.com/Billy775326/frontend-md/wiki/Example-jobright) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Midjourney →](https://github.com/Billy775326/frontend-md/wiki/Example-midjourney)
