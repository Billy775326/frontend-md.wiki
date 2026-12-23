[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Nike · 鞋款尺码筛选

**Find an available shoe size**

**给参与者的任务**　保留 42 码的前提下换一个颜色。哪种组合有货？是否需要换尺码？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A runner committed to EU 42 wants a color change without silently changing shoe size.

**体验目标**　中性商品区联动尺码和配色，组合缺货时阻止误加购。

Both images show the result of **Sunset**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nike-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nike/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L37)

[![Nike · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png)

**Visual reference · 视觉参考**　Oversized campaign photography gives way to a neutral retail grid and filter rail.

## DESIGN.md + UX.md

Let shoppers pin their size before exploring colors. Show the exact in-stock combination and a direct way back from the unavailable finish. 先锁定尺码，再对比两种配色的库存。选到缺货组合时可直接回到同尺码有货款。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nike-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/nike/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L57)

[![Nike · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nike`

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

## Review · 设计评审

Show size availability beside each selected color. Keep the size guide within reach of the selector.

**Trade-off · 取舍**　A product-wide stock badge hides unavailable combinations.

**Check in your project · 项目验收**　Select a size and change to a color without it. Explain the conflict before adding to the bag.

**Study prompt · 用户验证**　For apparel hold the chosen fit across colors. Verify that nobody interprets an unavailable combination as an unavailable size.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/nike.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L805) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

---

[← mydealz](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [Saint Laurent →](https://github.com/Billy775326/frontend-md/wiki/Example-ysl)
