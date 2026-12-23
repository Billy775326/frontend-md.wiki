[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Meta · 硬件兼容性比较

**Compare device compatibility**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/meta/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L789) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L13)

## DESIGN.md

**Visual reference · 视觉参考**　Large photographs alternate with white specification tables and feature icons.

The main task comes first. **Product guide** follows below. 主任务在上，相关资料在页面下方。

[![Meta · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/meta/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L19)

**UX.md**　`Compare connectors` → `Studio II · Adapter`　·　Undo / 返回　`Close matrix`

Place a connector matrix under the product image. Highlight the selected generation while leaving the alternative visible for comparison. 在产品图下按代际对齐充电底座接口，换代时高亮当前行并提示所需转接件。

[![Meta · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#meta`

`Generation 2` → `Adapter required`

Reset the UX version before trying the second image. **UX.md**　`Compare connectors` → `Studio II · Adapter`　·　Undo / 返回　`Close matrix`

切换到第二版并重置，再按上面的操作复现右图。打开 **Product guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Start from a device family and expose compatibility fields in a shared grid. Keep the selected accessory visible.

产品大图下对齐兼容规格，切换代际后解释配件适用性。

**Trade-off · 取舍**　Photography alone cannot establish connector or generation support.

**Check in your project · 项目验收**　Switch device generation and confirm affected accessories update with a reason.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/meta.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Airbnb](https://github.com/Billy775326/frontend-md/wiki/Example-airbnb) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [mydealz →](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz)
