[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Shopify · 店铺主题试装

**Preview a storefront theme**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/shopify/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L821) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L65)

## DESIGN.md

**Visual reference · 视觉参考**　Cinematic dark presentation and light product surfaces offer two distinct viewing contexts.

The main task comes first. **Store settings** follows below. 主任务在上，相关资料在页面下方。

[![Shopify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/shopify/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L72)

**UX.md**　`Preview phone` → `Phone · 320 px`　·　Undo / 返回　`Fit storefront`

Test long product names in a phone-width storefront before publishing. Preserve the live theme label outside the constrained preview. 用真实长度的商品名检查窄屏换行，切换草稿时线上主题标记始终留在预览外。

[![Shopify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#shopify`

`Try Studio` → `Unpublished draft`

Reset the UX version before trying the second image. **UX.md**　`Preview phone` → `Phone · 320 px`　·　Undo / 返回　`Fit storefront`

切换到第二版并重置，再按上面的操作复现右图。打开 **Store settings**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Separate theme browsing from previewing the merchant's own inventory. Label the live theme and the draft throughout.

深色画廊选主题，浅色预览验证真实商品长度，试装不改变线上主题。

**Trade-off · 取舍**　A gallery thumbnail cannot reveal how long item names will wrap.

**Check in your project · 项目验收**　Preview a theme with long titles, leave and verify the live storefront selection has not changed.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/shopify.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Saint Laurent](https://github.com/Billy775326/frontend-md/wiki/Example-ysl) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [Starbucks →](https://github.com/Billy775326/frontend-md/wiki/Example-starbucks)
