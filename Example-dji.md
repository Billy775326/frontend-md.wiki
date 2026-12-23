[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# DJI · 摄影设备选型

**Match a camera to a shot**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/dji/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L861) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L38)

## DESIGN.md

**Visual reference · 视觉参考**　Square photographic tiles with clear gutters separate hardware families while rounded actions invite inspection.

The main task comes first. **Shoot notes** follows below. 主任务在上，相关资料在页面下方。

[![DJI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/dji/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L52)

**UX.md**　`Compare shots` → `Coast · Air 2`　·　Undo / 返回　`Single frame`

Keep the frame and its capture settings together. Use a contact sheet to compare focal lengths without losing which camera took each shot. 对照样片时把机身和镜头参数固定在各自照片下，当前场景单独标记。

[![DJI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#dji`

`Coast` → `24 mm`

Reset the UX version before trying the second image. **UX.md**　`Compare shots` → `Coast · Air 2`　·　Undo / 返回　`Single frame`

切换到第二版并重置，再按上面的操作复现右图。打开 **Shoot notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pair a sample shot with its capture settings and link to the matching hardware configuration.

方形样片紧邻拍摄参数，切换场景后设备与镜头同步变化。

**Trade-off · 取舍**　A gallery without settings makes visually similar examples hard to reproduce.

**Check in your project · 项目验收**　Switch sample scenes and verify the device, lens and settings follow the selected image.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/dji.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Apple](https://github.com/Billy775326/frontend-md/wiki/Example-apple) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Ghost →](https://github.com/Billy775326/frontend-md/wiki/Example-ghost)
