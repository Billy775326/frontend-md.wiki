[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# v0 · 生成页面迭代

**Iterate on a generated screen**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/v0/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L173) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L251)

## DESIGN.md

**Visual reference · 视觉参考**　A single prompt and fine-edged white panels give the draft and its output separate frames.

The main task comes first. **Revision notes** follows below. 主任务在上，相关资料在页面下方。

[![v0 · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/v0/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L374)

**UX.md**　`Compare with v1` → `Restore target`　·　Undo / 返回　`Close comparison`

Preview the restore target beside the working build. A failed build stays in history and previewing v1 never overwrites v2. 恢复前并排看目标版本和当前可用版本。失败构建留在历史里，预览不改工作版本。

[![v0 · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#v0`

`Restore v1` → `v1 restored`

Reset the UX version before trying the second image. **UX.md**　`Compare with v1` → `Restore target`　·　Undo / 返回　`Close comparison`

切换到第二版并重置，再按上面的操作复现右图。打开 **Revision notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep a preview beside the request. Give each generation its own revision and let a user restore one without losing later drafts.

白色分栏并列需求和预览，生成失败保留已完成版本，恢复旧稿无需覆盖新稿。

**Trade-off · 取舍**　Overwriting the preview on every submission removes the basis for comparison.

**Check in your project · 项目验收**　Submit two revisions, fail a third and restore the first. The second remains available.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/v0.md) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

---

[← Together AI](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [VoltAgent →](https://github.com/Billy775326/frontend-md/wiki/Example-voltagent)
