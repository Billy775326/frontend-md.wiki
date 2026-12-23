[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# VoltAgent · 智能体事件排查

**Inspect agent events**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/voltagent/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L181) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L266)

## DESIGN.md

**Visual reference · 视觉参考**　An electric-green accent on near-black surfaces and editor mockups support concentrated log reading.

The main task comes first. **Trace context** follows below. 主任务在上，相关资料在页面下方。

[![VoltAgent · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/voltagent/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L397)

**UX.md**　`Failures only` → `1 timeout`　·　Undo / 返回　`All events`

Isolate the failure line without consuming buffered events. Preserve the pause state and show the newer count while the filter is active. 单独查失败行时保留暂停位置和新事件计数，恢复跟随后仍可切回完整日志。

[![VoltAgent · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#voltagent`

`Pause and inspect` → `3 newer events`

Reset the UX version before trying the second image. **UX.md**　`Failures only` → `1 timeout`　·　Undo / 返回　`All events`

切换到第二版并重置，再按上面的操作复现右图。打开 **Trace context**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Reserve green for the selected trace cursor. Pair each event with an explicit outcome and pause following the live tail during inspection.

深色日志用亮绿定位当前事件，查看旧失败时暂停跟随并提示新增数量。

**Trade-off · 取舍**　Coloring every successful event green overwhelms the current selection.

**Check in your project · 项目验收**　Pause on an older failure and append new events. Selection stays fixed and a count offers a way back to live output.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/voltagent.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

---

[← v0](https://github.com/Billy775326/frontend-md/wiki/Example-v0) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [xAI →](https://github.com/Billy775326/frontend-md/wiki/Example-x-ai)
