**Nike · 鞋款尺码筛选**

**Find an available shoe size**　Let shoppers pin their size before exploring colors. Show the exact in-stock combination and a direct way back from the unavailable finish. 先锁定尺码，再对比两种配色的库存。选到缺货组合时可直接回到同尺码有货款。

[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　保留 42 码的前提下换一个颜色。哪种组合有货？是否需要换尺码？

<a name="example-nike"></a>

**Same action · 同一步操作**　`Sunset` → `Size 42 unavailable`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png" width="49%" align="top" alt="Nike · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png" width="49%" align="top" alt="Nike · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png" width="100%" align="top" alt="Nike · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png" width="100%" align="top" alt="Nike · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nike)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Track runner**
>
> Choose a road shoe in a finish available in your size.

**Base example · 基础示例**　`Sunset` → `Size 42 unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Tempo 03
Road edition
Slate
Sunset
EU 42
26.5 cm
Size 42 unavailable · Choose Slate to keep this size.
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nike/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nike-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L37)

**Visual reference · 视觉参考**　Oversized campaign photography gives way to a neutral retail grid and filter rail.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　中性商品区联动尺码和配色，组合缺货时阻止误加购。

**Same action · 同一步操作**　`Sunset` → `Size 42 unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Tempo 03
Road edition
Slate
Sunset
EU 42
26.5 cm
Size 42 unavailable · Choose Slate to keep this size.
Find EU 42 colors
EU 42 · 26.5 cm
Size held
EU 42
Length
26.5 cm
Alternative
Slate
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/nike/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nike-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L57)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A runner committed to EU 42 wants a color change without silently changing shoe size.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nike`

Reset before each trial. Keep the steps within a trial together. Open **Product details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Product details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　查 42 码库存，换到日落色，找到有货配色并切回。

`Find EU 42 colors` → `Sunset` → `Slate`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/commerce.js#L27)

**Separate trial · 重置后另试**

**UX.md**　`Find EU 42 colors` → `Slate · Available`　·　Undo / 返回　`Hide stock by color`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Tempo 03
Road edition
Slate
Sunset
EU 42
26.5 cm
In stock · Slate / 42
Hide stock by color
EU 42 · 26.5 cm
Slate · Available
Sunset · Sold out
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Bind add-to-bag to the size and color pair under the product image. If stock changes on submit, retain the combination for correction.

按尺码配色组合加购，提交时缺货保留原组合。

Show size availability beside each selected color. Keep the size guide within reach of the selector.

**Trade-off · 取舍**　A product-wide stock badge hides unavailable combinations.

**Check in your project · 项目验收**　Select a size and change to a color without it. Explain the conflict before adding to the bag.

**Study prompt · 用户验证**　For apparel hold the chosen fit across colors. Verify that nobody interprets an unavailable combination as an unavailable size.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← mydealz](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#user-content-example-nike) · [Saint Laurent →](https://github.com/Billy775326/frontend-md/wiki/Example-ysl)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/nike.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L805) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

[↑ Compare · 返回对照图](#user-content-example-nike)
