[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Jobright · 职位匹配初筛

**Triage job matches**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/jobright/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L77) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L96)

## DESIGN.md

**Visual reference · 视觉参考**　Mint bands create clear groups while condensed display type gives titles prominence over supporting criteria.

The main task comes first. **Search preferences** follows below. 主任务在上，相关资料在页面下方。

[![Jobright · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/jobright/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L156)

**UX.md**　`Check portfolio fit` → `Accessible forms`　·　Undo / 返回　`Hide criteria`

Show which portfolio evidence supports each recommendation. Hiding a role must remove its explanation and undo must restore the original rank. 按职位展开匹配证据，忽略后同步移除该条依据，撤销时按原排序恢复。

[![Jobright · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#jobright`

`Dismiss` → `1 job hidden`

Reset the UX version before trying the second image. **UX.md**　`Check portfolio fit` → `Accessible forms`　·　Undo / 返回　`Hide criteria`

切换到第二版并重置，再按上面的操作复现右图。打开 **Search preferences**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Group jobs by review state and show a short reason for each match. Place Save alongside the job and offer recovery after dismissal.

薄荷色分组区分待看和已看，职位旁列出匹配依据，撤销忽略后回原位。

**Trade-off · 取舍**　A score-only ranking hides a missing requirement behind a confident number.

**Check in your project · 项目验收**　Dismiss one filtered job, undo and confirm its reason and prior position return.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/jobright.md) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Hugging Face](https://github.com/Billy775326/frontend-md/wiki/Example-huggingface) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [LangChain →](https://github.com/Billy775326/frontend-md/wiki/Example-langchain)
