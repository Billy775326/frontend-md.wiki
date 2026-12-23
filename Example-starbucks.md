[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Starbucks · 自取饮品定制

**Customize a pickup order**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/starbucks/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L829) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L79)

## DESIGN.md

**Visual reference · 视觉参考**　Warm cream sections and a strong green identity give customization groups a consistent frame.

The main task comes first. **Drink details** follows below. 主任务在上，相关资料在页面下方。

[![Starbucks · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/starbucks/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L90)

**UX.md**　`Review drink` → `West end · Grande`　·　Undo / 返回　`Edit drink`

Summarize the drink separately from store availability. If the milk becomes unavailable, interrupt review while preserving the compatible choices. 切店后复核饮品，保留杯型和冰量，缺货时明确需要重新选奶或门店。

[![Starbucks · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#starbucks`

`Central station` → `Oat drink unavailable`

Reset the UX version before trying the second image. **UX.md**　`Review drink` → `West end · Grande`　·　Undo / 返回　`Edit drink`

切换到第二版并重置，再按上面的操作复现右图。打开 **Drink details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep size, substitutions and selected store in a running order summary. Explain unavailable options after store changes.

暖白分组定制饮品，绿色摘要保留门店与规格，切店只提示失效选项。

**Trade-off · 取舍**　A linear wizard hides the combined impact of several customizations.

**Check in your project · 项目验收**　Change store after customization. Keep available choices and identify just the unavailable ones.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/starbucks.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Shopify](https://github.com/Billy775326/frontend-md/wiki/Example-shopify) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)
