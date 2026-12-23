[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Shopify · 店铺主题试装

**Preview a storefront theme**

**给参与者的任务**　用另一个主题在手机上检查长商品名。离开后顾客看到哪个主题？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A merchant wants to see a long title on a phone while trying a theme that is still unpublished.

**体验目标**　深色画廊选主题，浅色预览验证真实商品长度，试装不改变线上主题。

Both images show the result of **Try Studio**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Storefront themes**
>
> Preview an alternative storefront with your current products.

**Base example · 基础示例**　`Try Studio` → `Unpublished draft`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Live · Canvas
Leave preview
Studio
Unpublished draft
Handmade stoneware breakfast set with linen napkins
Collection 04 · $79
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/shopify-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/shopify/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L65)

[![Shopify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png)

**Visual reference · 视觉参考**　Cinematic dark presentation and light product surfaces offer two distinct viewing contexts.

## DESIGN.md + UX.md

Test long product names in a phone-width storefront before publishing. Preserve the live theme label outside the constrained preview. 用真实长度的商品名检查窄屏换行，切换草稿时线上主题标记始终留在预览外。

**Same action · 同一步操作**　`Try Studio` → `Unpublished draft`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Live
Canvas
Trial
Studio
Status
Draft
Preview phone
Responsive
Live · Canvas
Leave preview
Studio
Unpublished draft
Handmade stoneware breakfast set with linen napkins
Collection 04 · $79
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/shopify-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/shopify/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L72)

[![Shopify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#shopify`

Reset before each trial. Keep the steps within a trial together. Open **Store settings** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Store settings**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　试装 Studio，切到手机宽度检查长标题，离开预览核对线上主题。

`Try Studio` → `Preview phone` → `Fit storefront` → `Leave preview`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/commerce.js#L49)

**Separate trial · 重置后另试**

**UX.md**　`Preview phone` → `Phone · 320 px`　·　Undo / 返回　`Fit storefront`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Fit storefront
Phone · 320 px
Live · Canvas
Try Studio
Canvas
Current theme
Handmade stoneware breakfast set with linen napkins
Collection 04 · $79
~~~

</details>

## Review · 设计评审

Separate theme browsing from previewing the merchant's own inventory. Label the live theme and the draft throughout.

**Trade-off · 取舍**　A gallery thumbnail cannot reveal how long item names will wrap.

**Check in your project · 项目验收**　Preview a theme with long titles, leave and verify the live storefront selection has not changed.

**Study prompt · 用户验证**　For campaign editors name the deployed version alongside drafts. Ask a second person which theme visitors currently see.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/shopify.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L821) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Saint Laurent](https://github.com/Billy775326/frontend-md/wiki/Example-ysl) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [Starbucks →](https://github.com/Billy775326/frontend-md/wiki/Example-starbucks)
