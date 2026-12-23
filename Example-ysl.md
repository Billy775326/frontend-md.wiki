[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Saint Laurent · 服装细节查看

**Inspect garment details**

**给参与者的任务**　近看夹克的织纹，再返回整套造型。请指出刚才查看的颜色与尺码。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A shopper wants to inspect the fabric of a saved jacket without losing size or finish.

**体验目标**　方正留白让服装图优先，放大控件避开细节，关闭后保留尺码配色。

Both images show the result of **Inspect weave**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ysl-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ysl/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L49)

[![Saint Laurent · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png)

**Visual reference · 视觉参考**　Small uppercase labels and square framing leave the photographs almost uninterrupted.

## DESIGN.md + UX.md

Keep a minimal fitting note below the image. Carry color and size into the fabric inspection without covering the weave. 把试穿记录放在照片外，切换织物细节时保留色号和尺码。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ysl-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/ysl/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L109)

[![Saint Laurent · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ysl`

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

## Review · 设计评审

Put zoom and material information outside the garment image. Retain the chosen size while examining alternate views.

**Trade-off · 取舍**　Persistent overlays obscure stitching and texture.

**Check in your project · 项目验收**　Zoom a detail, switch image and close. Return to the chosen size and color.

**Study prompt · 用户验证**　For furniture swatches preserve the selected finish. Ask which configuration the enlarged weave belongs to.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/ysl.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L813) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Nike](https://github.com/Billy775326/frontend-md/wiki/Example-nike) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [Shopify →](https://github.com/Billy775326/frontend-md/wiki/Example-shopify)
