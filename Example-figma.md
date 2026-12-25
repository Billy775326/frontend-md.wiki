**Figma · 设计稿批注审阅**

**Review spatial annotations**　Bind resolution to pin 03 on the heading layer. Carry the state into close-up and allow reopening the discussion from the same pin. 把解决状态绑定到标题图层的 03 号批注，缩放后仍可重开该条讨论。

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　处理标题上的第三条批注。缩小画布后又想讨论，能否找到同一条意见？

<a name="example-figma"></a>

**Same action · 同一步操作**　`Zoom to pin 3` → `200% · Heading`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png" width="49%" align="top" alt="Figma · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png" width="49%" align="top" alt="Figma · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png" width="100%" align="top" alt="Figma · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png" width="100%" align="top" alt="Figma · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-figma)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Landing page annotations**
>
> Check the heading position on a landing page with the design team.

**Base example · 基础示例**　`Zoom to pin 3` → `200% · Heading`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
200% · Heading
03 ● Weekend
03 · Heading layer
Mina · Can the title move up a little?
Fit artboard
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/figma/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/figma-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L47)

**Visual reference · 视觉参考**　Black-and-white framing separates the interface from large irregular pastel regions.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　黑白框架突出彩色画布，批注绑定元素，缩放后仍能定位。

**Same action · 同一步操作**　`Zoom to pin 3` → `200% · Heading`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Anchor
Heading
Pin
03
Magnification
200%
200% · Heading
03 ● Weekend
03 · Heading layer
Mina · Can the title move up a little?
Fit artboard
Resolve pin 03
Heading layer
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/figma/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/figma-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L42)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A collaborator needs to resolve one comment on a heading at high zoom and find it again.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#figma`

Reset before each trial. Keep the steps within a trial together. Open **Layers** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Layers**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　放大到第三条批注，解决后缩回画板，再打开同一条。

`Zoom to pin 3` → `Resolve pin 03` → `Fit artboard` → `Reopen pin 03`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L28)

**Separate trial · 重置后另试**

**UX.md**　`Resolve pin 03` → `03 ✓`　·　Undo / 返回　`Reopen pin 03`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
100% · Artboard
03 ✓ Weekend
03 · Resolved on heading
Mina · Can the title move up a little?
Zoom to pin 3
Reopen pin 03
Heading layer
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Canvas tools · 画布工具](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/canvas.md)　Attach comment pins to element coordinates within the color canvas. If the element is deleted, surface its thread in a detached list with the old name.

批注跟随元素，元素被删后仍能按原名称查看讨论。

Anchor numbered comments to the selected element. Synchronize a side thread with the canvas marker.

**Trade-off · 取舍**　Absolute screen coordinates detach feedback when the viewport changes.

**Check in your project · 项目验收**　Zoom, pan and resize. Selecting the third comment still reveals its intended element.

**Study prompt · 用户验证**　In a PDF review use page-relative coordinates. Check whether the resolved pin still points to the heading after scaling.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Dribbble](https://github.com/Billy775326/frontend-md/wiki/Example-dribbble) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#user-content-example-figma) · [Framer →](https://github.com/Billy775326/frontend-md/wiki/Example-framer)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/figma.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L637) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-figma)
