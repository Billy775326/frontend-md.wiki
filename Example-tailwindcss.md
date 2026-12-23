[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Tailwind CSS · 响应式样式调试

**Inspect a responsive utility**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/tailwindcss/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L309) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L183)

## DESIGN.md

**Visual reference · 视觉参考**　Faint drafting lines and monospaced utility names link layout geometry to code.

The main task comes first. **Style rules** follows below. 主任务在上，相关资料在页面下方。

[![Tailwind CSS · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png)

## DESIGN.md + UX.md

Keep the working surface visible while inspecting a setting. Zoom in or collapse the inspector for more space. 在工作区旁核对设置，可放大画布或收起检查器，保留编辑状态。

[![Tailwind CSS · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#tailwindcss`

`Wide · 840 px` → `Three columns`

Open **Style rules** and press Esc to return. In the UX version, inspect **Base** alongside your work. Try **Focus** to hide the panel.

打开 **Style rules**，按 Esc 返回。切到第二版，可在工作区旁核对 **Base**，再点 **Focus** 收起资料区。

## Review · 设计评审

Let users select a class and resize the specimen. Highlight the active breakpoint and corresponding rule together.

网格对照等宽类名，拖动宽度时同步标出断点和生效规则。

**Trade-off · 取舍**　Static swatches cannot show when a class takes effect.

**Check in your project · 项目验收**　Cross one breakpoint in both directions and verify the active rule tracks the rendered property.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/tailwindcss.md) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

---

[← Svelte](https://github.com/Billy775326/frontend-md/wiki/Example-svelte) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Vercel →](https://github.com/Billy775326/frontend-md/wiki/Example-vercel)
