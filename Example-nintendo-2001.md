[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro)

# Nintendo.com (2001) · 复古媒体库浏览

**Browse a retro media library**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nintendo-2001/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1077) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L14)

## DESIGN.md

**Visual reference · 视觉参考**　Beveled periwinkle panels and amber active markers evoke console navigation.

The main task comes first. **Library guide** follows below. 主任务在上，相关资料在页面下方。

[![Nintendo.com (2001) · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/nintendo-2001/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L15)

**UX.md**　`Text menu` → `Selected · Clips`　·　Undo / 返回　`Show artwork`

Use a quiet text mode for the console menu. Preserve the selected media, its item code and duration or page count when artwork is hidden. 切到纯文字菜单，保留当前媒体编号、时长或页数，不依赖动效辨认选中态。

[![Nintendo.com (2001) · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nintendo-2001`

`Manuals` → `Guide 07`

Reset the UX version before trying the second image. **UX.md**　`Text menu` → `Selected · Clips`　·　Undo / 返回　`Show artwork`

切换到第二版并重置，再按上面的操作复现右图。打开 **Library guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pair the illuminated section with a text label and visible focus. Offer direct links to categories without animation.

金属面板配琥珀色选中态和文字标识，减少动效时仍能用键盘切换。

**Trade-off · 取舍**　A hover-driven animated console makes category changes inaccessible on touch.

**Check in your project · 项目验收**　Enable reduced motion and switch categories by keyboard. The active label and content stay synchronized.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/retro/nintendo-2001.md) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[← Dell (1996)](https://github.com/Billy775326/frontend-md/wiki/Example-dell-1996) · [Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro)
