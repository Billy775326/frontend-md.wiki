[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro)

# Nintendo.com (2001) · 复古媒体库浏览

**Browse a retro media library**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Media library**
>
> Browse the media archive using a keyboard or pointer.

**Base example · 基础示例**　`Manuals` → `Guide 07`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Clips
Manuals
Guides
Guide 07
Controller setup · 8 pages
Reduced motion · Direct navigation
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nintendo-2001-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nintendo-2001/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L14)

[![Nintendo.com (2001) · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png)

**Visual reference · 视觉参考**　Beveled periwinkle panels and amber active markers evoke console navigation.

## DESIGN.md + UX.md

Use a quiet text mode for the console menu. Preserve the selected media, its item code and duration or page count when artwork is hidden. 切到纯文字菜单，保留当前媒体编号、时长或页数，不依赖动效辨认选中态。

**UX.md**　`Text menu` → `Selected · Clips`　·　Undo / 返回　`Show artwork`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Show artwork
Clips
Manuals
Selected · Clips
Clip 04 · Studio tour
3 min
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nintendo-2001-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/nintendo-2001/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L15)

[![Nintendo.com (2001) · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nintendo-2001`

Choose a version and reset before each action. Open **Library guide** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Library guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pair the illuminated section with a text label and visible focus. Offer direct links to categories without animation.

金属面板配琥珀色选中态和文字标识，减少动效时仍能用键盘切换。

**Trade-off · 取舍**　A hover-driven animated console makes category changes inaccessible on touch.

**Check in your project · 项目验收**　Enable reduced motion and switch categories by keyboard. The active label and content stay synchronized.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/retro/nintendo-2001.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1077) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[← Dell (1996)](https://github.com/Billy775326/frontend-md/wiki/Example-dell-1996) · [Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro)
