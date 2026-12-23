[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Runway · 视频片段裁切

**Trim a video shot**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/runwayml/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L157) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L227)

## DESIGN.md

**Visual reference · 视觉参考**　Edge-to-edge film imagery dominates a dark stage with restrained editorial controls.

The main task comes first. **Edit list** follows below. 主任务在上，相关资料在页面下方。

[![Runway · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/runwayml/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L339)

**UX.md**　`Preview range` → `Loop · 04–10`　·　Undo / 返回　`Exit range preview`

Use the space below the frame for a proportional trim track. Preview the selected interval before committing and keep the source recoverable. 画面下方用等比例轨道预览入出点，预览不会裁剪原片，应用后可以恢复。

[![Runway · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#runwayml`

`Trim to selection` → `Clip duration · 6 s`

Reset the UX version before trying the second image. **UX.md**　`Preview range` → `Loop · 04–10`　·　Undo / 返回　`Exit range preview`

切换到第二版并重置，再按上面的操作复现右图。打开 **Edit list**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Place in and out handles directly under the preview. Expose timecode fields for precise keyboard edits and a bounded playback loop.

暗色画面下方放入出点与时间码，键盘可精调，回放限定在选段内。

**Trade-off · 取舍**　Persistent tool cards over the image hide framing near the edges.

**Check in your project · 项目验收**　Set both endpoints by keyboard, replay and verify playback stays inside the marked range.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/runwayml.md) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

---

[← Replicate](https://github.com/Billy775326/frontend-md/wiki/Example-replicate) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Together AI →](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai)
