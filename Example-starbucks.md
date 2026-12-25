**Starbucks · 自取饮品定制**

**Customize a pickup order**　Summarize the drink separately from store availability. If the milk becomes unavailable, interrupt review while preserving the compatible choices. 切店后复核饮品，保留杯型和冰量，缺货时明确需要重新选奶或门店。

[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　到另一家门店取同一杯饮料。哪些要求还能沿用，哪项要重新向顾客确认？

<a name="example-starbucks"></a>

**Same action · 同一步操作**　`Central station` → `Oat drink unavailable`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png" width="49%" align="top" alt="Starbucks · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png" width="49%" align="top" alt="Starbucks · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png" width="100%" align="top" alt="Starbucks · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png" width="100%" align="top" alt="Starbucks · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-starbucks)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/starbucks/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/starbucks-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L79)

**Visual reference · 视觉参考**　Warm cream sections and a strong green identity give customization groups a consistent frame.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖白分组定制饮品，绿色摘要保留门店与规格，切店只提示失效选项。

**Same action · 同一步操作**　`Central station` → `Oat drink unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Before choosing a substitute
Keep Grande
Keep light ice
Confirm milk with customer
West end
Central station
Iced latte
Grande
Light ice
Oat drink
Oat drink unavailable
Size and ice retained · Change milk or store.
Review drink
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/starbucks/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/starbucks-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L90)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A commuter changing pickup stores wants to retain the drink details while identifying the unavailable ingredient.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#starbucks`

Reset before each trial. Keep the steps within a trial together. Open **Drink details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Drink details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　打开饮品摘要，更换到车站门店，核对规格与冰量，返回原店。

`Review drink` → `Central station` → `West end`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/commerce.js#L58)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Make the green summary own the store switch. On a store change, recheck unavailable modifiers before asking for a full drink review.

从摘要换店，仅重新核对失效配料。

Keep size, substitutions and selected store in a running order summary. Explain unavailable options after store changes.

**Trade-off · 取舍**　A linear wizard hides the combined impact of several customizations.

**Check in your project · 项目验收**　Change store after customization. Keep available choices and identify just the unavailable ones.

**Study prompt · 用户验证**　For food ordering never substitute a dietary choice silently. Ask which ingredient needs attention and what survived the move.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Shopify](https://github.com/Billy775326/frontend-md/wiki/Example-shopify) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#user-content-example-starbucks)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/starbucks.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L829) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-starbucks)
