[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Retro Web · 复古网页

<a name="examples"></a>

<details>
<summary>Browse 2 examples · 按任务选择示例（2）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Dell (1996)](https://github.com/Billy775326/frontend-md/wiki/Example-dell-1996) | Navigate an archival catalogue · 复古产品目录导航 |
| [Nintendo.com (2001)](https://github.com/Billy775326/frontend-md/wiki/Example-nintendo-2001) | Browse a retro media library · 复古媒体库浏览 |

</details>

Keep the period styling but make every destination available through labels, keyboard navigation and a fallback for missing media.

保留年代感，用文字、键盘和媒体失效时的替代入口保证可访问。

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## Dell (1996) · 复古产品目录导航

**Navigate an archival catalogue**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/dell-1996/UX.md)

**User journey · 用户旅程**　A visitor with images disabled wants to locate a portable model through text alone.

**体验目标**　复古色带配文本目录，关闭图片仍可按型号查找和键盘访问。

Both images show the result of **Text index**. 两版在同一步截图，其他操作见下方试走路径。

Make the notebook code a direct keyboard destination from the colored directory. Retain text identification when imagery is unavailable.

**Base example · 基础示例**　`Text index` → `Model D-440`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dell-1996-design.png)

**Same action · 同一步操作**　`Text index` → `Model D-440`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dell-1996-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Dell (1996) · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png) | [![Dell (1996) · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Text index</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Ordering guide**，按 Esc 返回，核对操作结果是否保留。

进入文字索引，查找笔记本，返回目录后切回图片版。

`Text index` → `Find notebook` → `Back to directory` → `Picture catalogue`

**UX.md**　`Find notebook` → `Notebook matched`　·　Undo / 返回　`Back to directory`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-dell-1996) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L1) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

## Nintendo.com (2001) · 复古媒体库浏览

**Browse a retro media library**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/nintendo-2001/UX.md)

**User journey · 用户旅程**　A visitor using a keyboard wants to locate the controller manual without playing a clip.

**体验目标**　金属面板配琥珀色选中态和文字标识，减少动效时仍能用键盘切换。

Both images show the result of **Manuals**. 两版在同一步截图，其他操作见下方试走路径。

Use a quiet text mode for the console menu. Preserve the selected media, its item code and duration or page count when artwork is hidden.

**Base example · 基础示例**　`Manuals` → `Guide 07`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nintendo-2001-design.png)

**Same action · 同一步操作**　`Manuals` → `Guide 07`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nintendo-2001-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Nintendo.com (2001) · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design.png) | [![Nintendo.com (2001) · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nintendo-2001-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Manuals</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Library guide**，按 Esc 返回，核对操作结果是否保留。

打开文字菜单，切到手册，核对第七份说明的页数，再回到短片。

`Text menu` → `Manuals` → `Clips`

**UX.md**　`Text menu` → `Selected · Clips`　·　Undo / 返回　`Show artwork`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L15)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nintendo-2001) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L14) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
