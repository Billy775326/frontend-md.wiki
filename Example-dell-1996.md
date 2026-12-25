**Dell (1996) · 复古产品目录导航**

**Navigate an archival catalogue**　Make the notebook code a direct keyboard destination from the colored directory. Retain text identification when imagery is unavailable. 在彩色目录里可用键盘直接定位笔记本型号，关闭图片仍可核对分类。

[Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　图片没有加载出来时，怎样从目录里找出笔记本型号，避免误选台式机？

<a name="example-dell-1996"></a>

**Same action · 同一步操作**　`Text index` → `Model D-440`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png" width="49%" align="top" alt="Dell (1996) · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png" width="49%" align="top" alt="Dell (1996) · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png" width="100%" align="top" alt="Dell (1996) · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png" width="100%" align="top" alt="Dell (1996) · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-dell-1996)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Computer directory**
>
> Browse desktop and notebook systems by family or model number.

**Base example · 基础示例**　`Text index` → `Model D-440`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Picture catalogue
1996 collection
Model | Family | Reference
Model D-440 | Desktop | A04
Model N-220 | Notebook | B16
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/dell-1996/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dell-1996-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L1)

**Visual reference · 视觉参考**　A black frame surrounds flat, differently colored category ribbons reminiscent of early web directories.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　复古色带配文本目录，关闭图片仍可按型号查找和键盘访问。

**Same action · 同一步操作**　`Text index` → `Model D-440`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Text catalogue · D-440 is a desktop. Use the notebook index for portable systems.
Find notebook
Picture catalogue
1996 collection
Model | Family | Reference
Model D-440 | Desktop | A04
Model N-220 | Notebook | B16
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/dell-1996/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dell-1996-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A visitor with images disabled wants to locate a portable model through text alone.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#dell-1996`

Reset before each trial. Keep the steps within a trial together. Open **Ordering guide** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Ordering guide**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　进入文字索引，查找笔记本，返回目录后切回图片版。

`Text index` → `Find notebook` → `Back to directory` → `Picture catalogue`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/retro.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Find notebook` → `Notebook matched`　·　Undo / 返回　`Back to directory`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Back to directory
Notebook matched · N-220
Notebook / N-220
Portable systems · 1996 collection
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Keep a text model index beneath the retro bands when images fail. For reused model names, add a year before the destination link.

图片不可用仍能按文字查找，同名型号加年份。

Keep a text index and model identifiers inside the period styling. Stack categories in reading order when space is narrow.

**Trade-off · 取舍**　An image map would make names unsearchable and keyboard navigation unreliable.

**Check in your project · 项目验收**　Disable images and find a model by keyboard using its text identifier.

**Study prompt · 用户验证**　For archival product lists ensure keyboard navigation survives blocked images. Ask for the notebook model instead of its position.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro#user-content-example-dell-1996) · [Nintendo.com (2001) →](https://github.com/Billy775326/frontend-md/wiki/Example-nintendo-2001)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/retro/dell-1996.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1069) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

[↑ Compare · 返回对照图](#user-content-example-dell-1996)
