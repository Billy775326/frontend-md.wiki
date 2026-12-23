[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Retro Web · 复古网页

<a name="examples"></a>

[Dell (1996)](#user-content-example-dell-1996) · [Nintendo.com (2001)](#user-content-example-nintendo-2001)

<details>
<summary>All 2 walkthroughs · 按任务打开完整案例（2）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Dell (1996)](https://github.com/Billy775326/frontend-md/wiki/Example-dell-1996) | Navigate an archival catalogue · 复古产品目录导航 |
| [Nintendo.com (2001)](https://github.com/Billy775326/frontend-md/wiki/Example-nintendo-2001) | Browse a retro media library · 复古媒体库浏览 |

</details>

Keep the period styling but make every destination available through labels, keyboard navigation and a fallback for missing media.

保留年代感，用文字、键盘和媒体失效时的替代入口保证可访问。

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-dell-1996"></a>

## Dell (1996) · 复古产品目录导航

**Navigate an archival catalogue**　·　`Text index` → `Model D-440`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png" width="49%" align="top" alt="Dell (1996) · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png" width="49%" align="top" alt="Dell (1996) · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png" width="100%" align="top" alt="Dell (1996) · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png" width="100%" align="top" alt="Dell (1996) · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-dell-1996)

</details>

Make the notebook code a direct keyboard destination from the colored directory. Retain text identification when imagery is unavailable. 在彩色目录里可用键盘直接定位笔记本型号，关闭图片仍可核对分类。

<details>
<summary>Try both pages · 试一试　Text index</summary>

A visitor with images disabled wants to locate a portable model through text alone.

复古色带配文本目录，关闭图片仍可按型号查找和键盘访问。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Ordering guide**，按 Esc 返回，核对操作结果是否保留。

进入文字索引，查找笔记本，返回目录后切回图片版。

`Text index` → `Find notebook` → `Back to directory` → `Picture catalogue`

**UX.md**　`Find notebook` → `Notebook matched`　·　Undo / 返回　`Back to directory`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L1)

[14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-dell-1996) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/dell-1996/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-nintendo-2001"></a>

## Nintendo.com (2001) · 复古媒体库浏览

**Browse a retro media library**　·　`Manuals` → `Guide 07`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png" width="49%" align="top" alt="Nintendo.com (2001) · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png" width="49%" align="top" alt="Nintendo.com (2001) · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png" width="100%" align="top" alt="Nintendo.com (2001) · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png" width="100%" align="top" alt="Nintendo.com (2001) · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nintendo-2001)

</details>

Use a quiet text mode for the console menu. Preserve the selected media, its item code and duration or page count when artwork is hidden. 切到纯文字菜单，保留当前媒体编号、时长或页数，不依赖动效辨认选中态。

<details>
<summary>Try both pages · 试一试　Manuals</summary>

A visitor using a keyboard wants to locate the controller manual without playing a clip.

金属面板配琥珀色选中态和文字标识，减少动效时仍能用键盘切换。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Library guide**，按 Esc 返回，核对操作结果是否保留。

打开文字菜单，切到手册，核对第七份说明的页数，再回到短片。

`Text menu` → `Manuals` → `Clips`

**UX.md**　`Text menu` → `Selected · Clips`　·　Undo / 返回　`Show artwork`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L14)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L15)

[14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-nintendo-2001) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/nintendo-2001/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
