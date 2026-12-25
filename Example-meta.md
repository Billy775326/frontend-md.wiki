**Meta · 硬件兼容性比较**

**Compare device compatibility**　Place a connector matrix under the product image. Highlight the selected generation while leaving the alternative visible for comparison. 在产品图下按代际对齐充电底座接口，换代时高亮当前行并提示所需转接件。

[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　老底座配新一代设备还能直接用吗？把两代接口条件分别说清楚。

<a name="example-meta"></a>

**Same action · 同一步操作**　`Generation 2` → `Adapter required`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png" width="49%" align="top" alt="Meta · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png" width="49%" align="top" alt="Meta · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png" width="100%" align="top" alt="Meta · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png" width="100%" align="top" alt="Meta · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-meta)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/meta/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/meta-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L13)

**Visual reference · 视觉参考**　Large photographs alternate with white specification tables and feature icons.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　产品大图下对齐兼容规格，切换代际后解释配件适用性。

**Same action · 同一步操作**　`Generation 2` → `Adapter required`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio II
Generation 1
Generation 2
Charging dock
Adapter required · Different connector
Compare connectors
Studio II
Adapter
Charging dock
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/meta/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/meta-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L19)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A customer with an existing dock needs to check a second-generation device before choosing an accessory.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#meta`

Reset before each trial. Keep the steps within a trial together. Open **Product guide** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Product guide**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　对照接口再切第二代，找出转接需求，切回第一代复核。

`Compare connectors` → `Generation 2` → `Generation 1`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/commerce.js#L10)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Keep the device generation above accessory rows beneath the hero. Require a model number when generation alone cannot establish compatibility.

先选代际再查配件，代际不足以判定时核对型号。

Start from a device family and expose compatibility fields in a shared grid. Keep the selected accessory visible.

**Trade-off · 取舍**　Photography alone cannot establish connector or generation support.

**Check in your project · 项目验收**　Switch device generation and confirm affected accessories update with a reason.

**Study prompt · 用户验证**　For camera lenses pair mount and body generation. Ask which combination needs an additional purchase.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Airbnb](https://github.com/Billy775326/frontend-md/wiki/Example-airbnb) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#user-content-example-meta) · [mydealz →](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/meta.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L789) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-meta)
