[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Meta · 硬件兼容性比较

**Compare device compatibility**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Device compatibility**
>
> Match the desktop charging dock to your device generation.

**Base example · 基础示例**　`Generation 2` → `Adapter required`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio II
Generation 1
Generation 2
Charging dock
Adapter required · Different connector
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/meta-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/meta/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L13)

[![Meta · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png)

**Visual reference · 视觉参考**　Large photographs alternate with white specification tables and feature icons.

## DESIGN.md + UX.md

Place a connector matrix under the product image. Highlight the selected generation while leaving the alternative visible for comparison. 在产品图下按代际对齐充电底座接口，换代时高亮当前行并提示所需转接件。

**UX.md**　`Compare connectors` → `Studio II · Adapter`　·　Undo / 返回　`Close matrix`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio I
Generation 1
Generation 2
Charging dock
Direct connection
Close matrix
Device | Dock
Studio I | Direct
Studio II · Adapter | Different connector
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/meta-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/meta/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L19)

[![Meta · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#meta`

Choose a version and reset before each action. Open **Product guide** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Product guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Start from a device family and expose compatibility fields in a shared grid. Keep the selected accessory visible.

产品大图下对齐兼容规格，切换代际后解释配件适用性。

**Trade-off · 取舍**　Photography alone cannot establish connector or generation support.

**Check in your project · 项目验收**　Switch device generation and confirm affected accessories update with a reason.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/meta.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L789) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Airbnb](https://github.com/Billy775326/frontend-md/wiki/Example-airbnb) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [mydealz →](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz)
