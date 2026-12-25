**Saint Laurent · 服装细节查看**

**Inspect garment details**　Keep a minimal fitting note below the image. Carry color and size into the fabric inspection without covering the weave. 把试穿记录放在照片外，切换织物细节时保留色号和尺码。

[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　近看夹克的织纹，再返回整套造型。请指出刚才查看的颜色与尺码。

<a name="example-ysl"></a>

**Same action · 同一步操作**　`Inspect weave` → `Linen detail`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png" width="49%" align="top" alt="Saint Laurent · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png" width="49%" align="top" alt="Saint Laurent · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png" width="100%" align="top" alt="Saint Laurent · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png" width="100%" align="top" alt="Saint Laurent · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ysl)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Atelier / Look 08**
>
> Inspect the fabric and cut of a linen jacket.

**Base example · 基础示例**　`Inspect weave` → `Linen detail`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
COLLECTION 08
Linen detail
Espresso
Size 40
Back to jacket
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ysl/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ysl-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L49)

**Visual reference · 视觉参考**　Small uppercase labels and square framing leave the photographs almost uninterrupted.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　方正留白让服装图优先，放大控件避开细节，关闭后保留尺码配色。

**Same action · 同一步操作**　`Inspect weave` → `Linen detail`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Look 08
Espresso
Size
40
Detail
Linen
COLLECTION 08
Linen detail
Espresso
Size 40
Back to jacket
Remember this look
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/ysl/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ysl-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L109)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A shopper wants to inspect the fabric of a saved jacket without losing size or finish.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ysl`

Reset before each trial. Keep the steps within a trial together. Open **Garment details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Garment details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　记住当前造型，进入面料细节，回到外套，核对颜色与尺码后取消记录。

`Remember this look` → `Inspect weave` → `Back to jacket` → `Forget look`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/commerce.js#L35)

**Separate trial · 重置后另试**

**UX.md**　`Remember this look` → `Look 08 saved`　·　Undo / 返回　`Forget look`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
COLLECTION 08
Tailored jacket
Espresso
Size 40
Inspect weave
Forget look
Look 08 saved · Espresso / 40
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Temporary dialog · 临时弹窗](https://github.com/Billy775326/frontend-md/blob/main/patterns/overlays/dialog.md)　Place temporary zoom controls in the image margin. If shoppers compare two fabrics repeatedly, keep both swatches visible outside zoom.

临时放大用留白区，反复比面料时保留两个色样。

Put zoom and material information outside the garment image. Retain the chosen size while examining alternate views.

**Trade-off · 取舍**　Persistent overlays obscure stitching and texture.

**Check in your project · 项目验收**　Zoom a detail, switch image and close. Return to the chosen size and color.

**Study prompt · 用户验证**　For furniture swatches preserve the selected finish. Ask which configuration the enlarged weave belongs to.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Nike](https://github.com/Billy775326/frontend-md/wiki/Example-nike) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#user-content-example-ysl) · [Shopify →](https://github.com/Billy775326/frontend-md/wiki/Example-shopify)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/ysl.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L813) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-ysl)
