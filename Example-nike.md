[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Nike · 鞋款尺码筛选

**Find an available shoe size**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nike/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L805) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L37)

## DESIGN.md

**Visual reference · 视觉参考**　Oversized campaign photography gives way to a neutral retail grid and filter rail.

The main task comes first. **Product details** follows below. 主任务在上，相关资料在页面下方。

[![Nike · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/nike/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L57)

**UX.md**　`Find EU 42 colors` → `Slate · Available`　·　Undo / 返回　`Hide stock by color`

Let shoppers pin their size before exploring colors. Show the exact in-stock combination and a direct way back from the unavailable finish. 先锁定尺码，再对比两种配色的库存。选到缺货组合时可直接回到同尺码有货款。

[![Nike · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nike`

`Sunset` → `Size 42 unavailable`

Reset the UX version before trying the second image. **UX.md**　`Find EU 42 colors` → `Slate · Available`　·　Undo / 返回　`Hide stock by color`

切换到第二版并重置，再按上面的操作复现右图。打开 **Product details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show size availability beside each selected color. Keep the size guide within reach of the selector.

中性商品区联动尺码和配色，组合缺货时阻止误加购。

**Trade-off · 取舍**　A product-wide stock badge hides unavailable combinations.

**Check in your project · 项目验收**　Select a size and change to a color without it. Explain the conflict before adding to the bag.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/nike.md) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

---

[← mydealz](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [Saint Laurent →](https://github.com/Billy775326/frontend-md/wiki/Example-ysl)
