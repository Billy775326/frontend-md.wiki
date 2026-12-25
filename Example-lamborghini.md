**Lamborghini · 车身涂装预览**

**Preview exterior finishes**　Put both finishes under the same studio light for comparison. Leave the selection and camera independent of comparison mode. 在同一机位并排看两种车漆，切换选择不会改变光照或取景。

[Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　在同一角度和光照下看两种涂装。结束对照后车身最终选的是哪一种？

<a name="example-lamborghini"></a>

**Same action · 同一步操作**　`Glacier blue` → `Blue selected`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png" width="49%" align="top" alt="Lamborghini · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png" width="49%" align="top" alt="Lamborghini · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png" width="100%" align="top" alt="Lamborghini · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png" width="100%" align="top" alt="Lamborghini · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-lamborghini)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Exterior finish**
>
> Compare two finishes under the same light and camera angle.

**Base example · 基础示例**　`Glacier blue` → `Blue selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Solar gold
Glacier blue
Blue selected
Locked camera · Side profile · Studio light
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/lamborghini/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lamborghini-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L48)

**Visual reference · 视觉参考**　A near-black stage isolates illuminated body surfaces and contours.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暗色展台切换涂装时固定光照与视角，色板旁保留名称。

**Same action · 同一步操作**　`Glacier blue` → `Blue selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Paint
Glacier blue
View
Side profile
Solar gold
Glacier blue
Blue selected
Locked camera · Side profile · Studio light
Compare paints
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/lamborghini/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lamborghini-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L74)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A buyer needs to isolate paint color from lighting or angle changes.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#lamborghini`

Reset before each trial. Keep the steps within a trial together. Open **Finish guide** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Finish guide**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　选冰川蓝，打开同角度对照，返回金色检查光照条件。

`Glacier blue` → `Compare paints` → `Solar gold` → `Single car`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/automotive.js#L37)

**Separate trial · 重置后另试**

**UX.md**　`Compare paints` → `Fixed lighting`　·　Undo / 返回　`Single car`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Single car
Fixed lighting · Side profile
Solar gold
Glacier blue
Solar gold
Glacier blue
Gold selected
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Canvas tools · 画布工具](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/canvas.md)　Keep named swatches below the car silhouette and hold lighting steady. To review paint under another light, change lighting independently of paint.

色名避开车身，独立切换光照以核对漆面。

Keep viewing angle and lighting fixed while swapping labeled finishes. Offer a text list alongside swatches.

**Trade-off · 取舍**　Moving the camera with every color change confounds finish and reflection.

**Check in your project · 项目验收**　Switch between two finishes and back. The original angle, zoom and selected label return.

**Study prompt · 用户验证**　For finish samples compare under one light source. Ask which paint was selected after closing the pair.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Ferrari](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#user-content-example-lamborghini) · [Renault →](https://github.com/Billy775326/frontend-md/wiki/Example-renault)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/lamborghini.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1045) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-lamborghini)
