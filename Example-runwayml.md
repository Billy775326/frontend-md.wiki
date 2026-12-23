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

Keep the working surface visible while inspecting a setting. Zoom in or collapse the inspector for more space. 在工作区旁核对设置，可放大画布或收起检查器，保留编辑状态。

[![Runway · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#runwayml`

`Trim to selection` → `Clip duration · 6 s`

Open **Edit list** and press Esc to return. In the UX version, inspect **Opening** alongside your work. Try **Focus** to hide the panel.

打开 **Edit list**，按 Esc 返回。切到第二版，可在工作区旁核对 **Opening**，再点 **Focus** 收起资料区。

## Review · 设计评审

Place in and out handles directly under the preview. Expose timecode fields for precise keyboard edits and a bounded playback loop.

暗色画面下方放入出点与时间码，键盘可精调，回放限定在选段内。

**Trade-off · 取舍**　Persistent tool cards over the image hide framing near the edges.

**Check in your project · 项目验收**　Set both endpoints by keyboard, replay and verify playback stays inside the marked range.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/runwayml.md) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

---

[← Replicate](https://github.com/Billy775326/frontend-md/wiki/Example-replicate) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Together AI →](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai)
