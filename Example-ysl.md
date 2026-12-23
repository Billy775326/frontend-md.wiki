[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Saint Laurent · 服装细节查看

**Inspect garment details**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ysl-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/ysl/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L109)

[![Saint Laurent · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ysl`

Choose a version and reset before each action. Open **Garment details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Garment details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Put zoom and material information outside the garment image. Retain the chosen size while examining alternate views.

方正留白让服装图优先，放大控件避开细节，关闭后保留尺码配色。

**Trade-off · 取舍**　Persistent overlays obscure stitching and texture.

**Check in your project · 项目验收**　Zoom a detail, switch image and close. Return to the chosen size and color.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/ysl.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L813) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Nike](https://github.com/Billy775326/frontend-md/wiki/Example-nike) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [Shopify →](https://github.com/Billy775326/frontend-md/wiki/Example-shopify)
