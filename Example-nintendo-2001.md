**Nintendo.com (2001) · 复古媒体库浏览**

**Browse a retro media library**　Use a quiet text mode for the console menu. Preserve the selected media, its item code and duration or page count when artwork is hidden. 切到纯文字菜单，保留当前媒体编号、时长或页数，不依赖动效辨认选中态。

[Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　只使用键盘找到控制器设置说明。它有几页？切换到短片后如何确认所在栏目？

<a name="example-nintendo-2001"></a>

**Same action · 同一步操作**　`Manuals` → `Guide 07`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png" width="49%" align="top" alt="Nintendo.com (2001) · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png" width="49%" align="top" alt="Nintendo.com (2001) · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png" width="100%" align="top" alt="Nintendo.com (2001) · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png" width="100%" align="top" alt="Nintendo.com (2001) · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nintendo-2001)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nintendo-2001/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nintendo-2001-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L14)

**Visual reference · 视觉参考**　Beveled periwinkle panels and amber active markers evoke console navigation.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　金属面板配琥珀色选中态和文字标识，减少动效时仍能用键盘切换。

**Same action · 同一步操作**　`Manuals` → `Guide 07`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Text menu
Clips
Manuals
Guides
Guide 07
Controller setup · 8 pages
Reduced motion · Direct navigation
Manual
07
Topic
Controller setup
Length
8 pages
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/nintendo-2001/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nintendo-2001-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L15)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A visitor using a keyboard wants to locate the controller manual without playing a clip.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nintendo-2001`

Reset before each trial. Keep the steps within a trial together. Open **Library guide** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Library guide**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　打开文字菜单，切到手册，核对第七份说明的页数，再回到短片。

`Text menu` → `Manuals` → `Clips`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/retro.js#L13)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Switching views · 同级视图切换](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/tabs.md)　Pair the amber panel highlight with a named keyboard selection. When animation is disabled, show the destination immediately and keep focus on the selector.

琥珀选中态配文字，关闭动画时立即切换并保留焦点。

Pair the illuminated section with a text label and visible focus. Offer direct links to categories without animation.

**Trade-off · 取舍**　A hover-driven animated console makes category changes inaccessible on touch.

**Check in your project · 项目验收**　Enable reduced motion and switch categories by keyboard. The active label and content stay synchronized.

**Study prompt · 用户验证**　For an archive kiosk keep the selected category legible without animation. Ask for the page count using keys alone.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Dell (1996)](https://github.com/Billy775326/frontend-md/wiki/Example-dell-1996) · [Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro#user-content-example-nintendo-2001)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/retro/nintendo-2001.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1077) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

[↑ Compare · 返回对照图](#user-content-example-nintendo-2001)
