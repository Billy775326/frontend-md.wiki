[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Figma · 设计稿批注审阅

**Review spatial annotations**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/figma/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L637) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L47)

## DESIGN.md

**Visual reference · 视觉参考**　Black-and-white framing separates the interface from large irregular pastel regions.

The main task comes first. **Layers** follows below. 主任务在上，相关资料在页面下方。

[![Figma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/figma/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L42)

**UX.md**　`Resolve pin 03` → `03 ✓`　·　Undo / 返回　`Reopen pin 03`

Bind resolution to pin 03 on the heading layer. Carry the state into close-up and allow reopening the discussion from the same pin. 把解决状态绑定到标题图层的 03 号批注，缩放后仍可重开该条讨论。

[![Figma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#figma`

`Zoom to pin 3` → `200% · Heading`

Reset the UX version before trying the second image. **UX.md**　`Resolve pin 03` → `03 ✓`　·　Undo / 返回　`Reopen pin 03`

切换到第二版并重置，再按上面的操作复现右图。打开 **Layers**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Anchor numbered comments to the selected element. Synchronize a side thread with the canvas marker.

黑白框架突出彩色画布，批注绑定元素，缩放后仍能定位。

**Trade-off · 取舍**　Absolute screen coordinates detach feedback when the viewport changes.

**Check in your project · 项目验收**　Zoom, pan and resize. Selecting the third comment still reveals its intended element.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/figma.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Dribbble](https://github.com/Billy775326/frontend-md/wiki/Example-dribbble) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [Framer →](https://github.com/Billy775326/frontend-md/wiki/Example-framer)
