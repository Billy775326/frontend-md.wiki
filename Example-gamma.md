[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Gamma · 演示内容编排

**Reorder presentation sections**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/gamma/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L509) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L39)

## DESIGN.md

**Visual reference · 视觉参考**　A progression of sky gradients and rounded headings reinforces a sequence of sections.

The main task comes first. **Speaker notes** follows below. 主任务在上，相关资料在页面下方。

[![Gamma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gamma/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L50)

**UX.md**　`Locate Timeline` → `02 / Launch / 02`　·　Undo / 返回　`Hide location`

Show the selected page’s outline address outside the gradient preview. Recompute the parent section number after a move and keep the page order. 在预览上方标明选中页路径，章节移动后只更新父级编号，子页次序保持。

[![Gamma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#gamma`

`Move section up` → `02 · Market`

Reset the UX version before trying the second image. **UX.md**　`Locate Timeline` → `02 / Launch / 02`　·　Undo / 返回　`Hide location`

切换到第二版并重置，再按上面的操作复现右图。打开 **Speaker notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Provide an outline next to the slide preview. Move a section together with its child slides using keyboard controls.

渐变章节配大纲和预览，键盘整体移动章节时保留子页顺序。

**Trade-off · 取舍**　Thumbnail-only dragging makes section boundaries hard to preserve.

**Check in your project · 项目验收**　Move a three-slide section and verify its internal order and selected slide remain intact.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/gamma.md) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[← Cal.com](https://github.com/Billy775326/frontend-md/wiki/Example-cal) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [GitBook →](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook)
