[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Replicate · 推理结果复现

**Reproduce an inference result**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/replicate/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L149) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L215)

## DESIGN.md

**Visual reference · 视觉参考**　Warm paper, monospaced code wells and square example images make parameters and outputs easy to pair.

The main task comes first. **Run details** follows below. 主任务在上，相关资料在页面下方。

[![Replicate · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/replicate/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L324)

**UX.md**　`Diff parameters` → `No changes`　·　Undo / 返回　`Close diff`

Keep the saved run immutable. Compare pending parameters against the snapshot and flag exactly what a new run would change. 把已生成图片的参数锁定为快照，调整种子后可逐项比较，恢复后差异归零。

[![Replicate · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#replicate`

`Change seed to 92` → `Unsaved seed 92`

Reset the UX version before trying the second image. **UX.md**　`Diff parameters` → `No changes`　·　Undo / 返回　`Close diff`

切换到第二版并重置，再按上面的操作复现右图。打开 **Run details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Bind each preview to a frozen input snapshot. Offer a copyable invocation for that snapshot and mark subsequent edits as pending.

代码框绑定图片生成时的参数快照，更改种子后仍能复现旧结果。

**Trade-off · 取舍**　A live code block bound only to current controls can misrepresent an earlier result.

**Check in your project · 项目验收**　Change the seed after generation. Copying the previous run still yields its original seed and version.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/replicate.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Perplexity](https://github.com/Billy775326/frontend-md/wiki/Example-perplexity) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Runway →](https://github.com/Billy775326/frontend-md/wiki/Example-runwayml)
