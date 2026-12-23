[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Mastercard · 卡片权益查询

**Find a card benefit**

**给参与者的任务**　旅客换地区后还能使用休息室吗？这能说明整张卡都失效了吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A traveler wants to check whether the same sample benefit applies in a different region.

**体验目标**　暖色分区突出权益，地区与卡种联动，适用条件和期限就近展示。

Both images show the result of **Region B**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Travel benefits**
>
> Check the benefits that apply to a card in the destination region.

**Base example · 基础示例**　`Region B` → `Unavailable in Region B`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Region A
Region B
Studio Gold
Lounge access
Unavailable in Region B · Local partners excluded.
Sample card · Studio Gold
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mastercard-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mastercard/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L53)

[![Mastercard · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design.png)

**Visual reference · 视觉参考**　Warm stone and orange accents give long editorial descriptions clear entry points.

## DESIGN.md + UX.md

Compare regional restrictions against one fixed card. Show expiry with the eligible region and exclusion with the other region. 固定卡种对照两地权益，将有效期和排除条件分别绑定到地区。

**Same action · 同一步操作**　`Region B` → `Unavailable in Region B`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio Gold
Region B
Lounge access
Excluded
Region A
Region B
Studio Gold
Lounge access
Unavailable in Region B · Local partners excluded.
Sample card · Studio Gold
Compare regions
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mastercard-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mastercard/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L74)

[![Mastercard · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mastercard-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mastercard`

Reset before each trial. Keep the steps within a trial together. Open **Trip details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切换到 B 区，查看地区差别，回到 A 区确认适用条件。

`Region B` → `Compare regions` → `Region A`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L40)

**Separate trial · 重置后另试**

**UX.md**　`Compare regions` → `B · Excluded`　·　Undo / 返回　`Hide regions`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Region A
Region B
Studio Gold
Lounge access
Eligible until June 30
Sample card · Studio Gold
Hide regions
Studio Gold | Lounge
A · Eligible | Until June 30
B · Excluded | Local partners
~~~

</details>

## Review · 设计评审

Let readers narrow benefits by region and card type. Keep eligibility and expiry beside the benefit name.

**Trade-off · 取舍**　A photo carousel hides exclusions on a separate screen.

**Check in your project · 项目验收**　Change region and verify an unavailable benefit is explained before opening details.

**Study prompt · 用户验证**　For a museum pass separate venue exclusions from card validity. Ask whether the pass itself has expired.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/mastercard.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L709) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Kraken](https://github.com/Billy775326/frontend-md/wiki/Example-kraken) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Mercury →](https://github.com/Billy775326/frontend-md/wiki/Example-mercury)
