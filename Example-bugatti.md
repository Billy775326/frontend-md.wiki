[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# Bugatti · 工艺细节鉴赏

**Inspect craftsmanship details**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/bugatti/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1029) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L26)

## DESIGN.md

**Visual reference · 视觉参考**　Widely spaced uppercase text and restrained black framing reserve space for vehicle photographs.

The main task comes first. **Design notes** follows below. 主任务在上，相关资料在页面下方。

[![Bugatti · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bugatti/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L34)

**UX.md**　`Show inspection key` → `01 · Front alloy`　·　Undo / 返回　`Hide key`

Expose a numbered inspection key outside the photograph. Retain the camera number when moving between the silhouette and wheel. 在照片外按编号定位工艺细节，进出轮毂特写保留相机角度。

[![Bugatti · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bugatti`

`Inspect wheel` → `Detail 01`

Reset the UX version before trying the second image. **UX.md**　`Show inspection key` → `01 · Front alloy`　·　Undo / 返回　`Hide key`

切换到第二版并重置，再按上面的操作复现右图。打开 **Design notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Offer a small numbered detail index and full-resolution inspection with a return to the same view.

黑底大图配编号索引，放大工艺细节后回到原角度和标记。

**Trade-off · 取舍**　Permanent text overlays compete with surface finishes.

**Check in your project · 项目验收**　Open a detail, zoom and close. The original exterior angle and selected marker return.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/bugatti.md) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← BMW M](https://github.com/Billy775326/frontend-md/wiki/Example-bmw-m) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [Ferrari →](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari)
