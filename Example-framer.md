**Framer · 页面断点预览**

**Preview layout at different widths**　Measure the actual specimen against its requested width. Keep the ruler outside the artboard so it does not change the measurement. 把标尺放在画板外，对照 800 像素设计宽度，切到非预设值时更新差额。

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　想看画板处于两个预设之间的效果。试试 712 像素，说明比桌面基准窄了多少。

<a name="example-framer"></a>

**Same action · 同一步操作**　`Set 624 px` → `624 px · Custom`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png" width="49%" align="top" alt="Framer · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png" width="49%" align="top" alt="Framer · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png" width="100%" align="top" alt="Framer · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png" width="100%" align="top" alt="Framer · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-framer)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Canvas width**
>
> Inspect the cover layout between standard device widths.

**Base example · 基础示例**　`Set 624 px` → `624 px · Custom`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Use 800 px
624 px · Custom
North journal
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/framer/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/framer-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L63)

**Visual reference · 视觉参考**　White type and an almost black artboard frame give the specimen visual priority.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　黑色画板外放宽度控制，可直接输入非预设宽度并核对标尺。

**Same action · 同一步操作**　`Set 624 px` → `624 px · Custom`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Width in pixels 624
Apply width
Compare to desktop
Desktop reference · 800 px
Use 800 px
624 px · Custom
North journal
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/framer/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/framer-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L56)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A designer investigating an intermediate layout needs a reference width and the difference in pixels.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#framer`

Reset before each trial. Keep the steps within a trial together. Open **Viewport notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Viewport notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　打开桌面对照，选 624 像素，再恢复 800，核对比例。

`Compare to desktop` → `Set 624 px` → `Use 800 px`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L44)

**Separate trial · 重置后另试**

**UX.md**　`Compare to desktop` → `100% of desktop`　·　Undo / 返回　`Hide ruler`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide ruler
Desktop reference · 800 px
Requested width
100% of desktop
Set 624 px
800 px · Desktop
North journal
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Canvas tools · 画布工具](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/canvas.md)　Place the width input beside the board ruler, clear of the preview. Separate a fixed design width from fit-to-window scaling when the board overflows.

宽度输入跟随标尺，画板溢出时分清设计宽度与显示比例。

Put width handles outside the artboard and pair them with an editable pixel value. Keep the active section centered.

**Trade-off · 取舍**　Device presets alone miss failures between standard widths.

**Check in your project · 项目验收**　Enter a width between two presets and verify the ruler and actual content width agree.

**Study prompt · 用户验证**　For embed testing compare the inner frame to its actual host. Ask for the width loss in pixels and check for confusion with zoom.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Figma](https://github.com/Billy775326/frontend-md/wiki/Example-figma) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#user-content-example-framer) · [Miro →](https://github.com/Billy775326/frontend-md/wiki/Example-miro)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/framer.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L645) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

[↑ Compare · 返回对照图](#user-content-example-framer)
