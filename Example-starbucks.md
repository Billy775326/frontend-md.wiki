[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Starbucks · 自取饮品定制

**Customize a pickup order**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Pickup order**
>
> Customize an iced drink and check ingredients at the pickup store.

**Base example · 基础示例**　`Central station` → `Oat drink unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
West end
Central station
Iced latte
Grande
Light ice
Oat drink
Oat drink unavailable
Size and ice retained · Change milk or store.
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/starbucks-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/starbucks/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L79)

[![Starbucks · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png)

**Visual reference · 视觉参考**　Warm cream sections and a strong green identity give customization groups a consistent frame.

## DESIGN.md + UX.md

Summarize the drink separately from store availability. If the milk becomes unavailable, interrupt review while preserving the compatible choices. 切店后复核饮品，保留杯型和冰量，缺货时明确需要重新选奶或门店。

**UX.md**　`Review drink` → `West end · Grande`　·　Undo / 返回　`Edit drink`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
West end
Central station
Iced latte
Grande
Light ice
Oat drink
All choices available
Ready for pickup review
Edit drink
West end · Grande
Light ice
Oat drink · Available
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/starbucks-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/starbucks/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L90)

[![Starbucks · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#starbucks`

Choose a version and reset before each action. Open **Drink details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Drink details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep size, substitutions and selected store in a running order summary. Explain unavailable options after store changes.

暖白分组定制饮品，绿色摘要保留门店与规格，切店只提示失效选项。

**Trade-off · 取舍**　A linear wizard hides the combined impact of several customizations.

**Check in your project · 项目验收**　Change store after customization. Keep available choices and identify just the unavailable ones.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/starbucks.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L829) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Shopify](https://github.com/Billy775326/frontend-md/wiki/Example-shopify) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)
