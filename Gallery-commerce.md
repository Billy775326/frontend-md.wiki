[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# E-commerce & Retail · 电商与零售

<a name="examples"></a>

<details>
<summary>Browse 7 examples · 按任务选择示例（7）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Airbnb](https://github.com/Billy775326/frontend-md/wiki/Example-airbnb) | Shortlist accommodation · 住宿候选比较 |
| [Meta](https://github.com/Billy775326/frontend-md/wiki/Example-meta) | Compare device compatibility · 硬件兼容性比较 |
| [mydealz](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz) | Check whether an offer still applies · 优惠有效性核对 |
| [Nike](https://github.com/Billy775326/frontend-md/wiki/Example-nike) | Find an available shoe size · 鞋款尺码筛选 |
| [Saint Laurent](https://github.com/Billy775326/frontend-md/wiki/Example-ysl) | Inspect garment details · 服装细节查看 |
| [Shopify](https://github.com/Billy775326/frontend-md/wiki/Example-shopify) | Preview a storefront theme · 店铺主题试装 |
| [Starbucks](https://github.com/Billy775326/frontend-md/wiki/Example-starbucks) | Customize a pickup order · 自取饮品定制 |

</details>

Help people compare compatible options without losing preferences. Recheck availability before commitment.

保留已选偏好，按兼容条件对比，下单前复核可用性。

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## Airbnb · 住宿候选比较

**Shortlist accommodation**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/airbnb/UX.md)

**User journey · 用户旅程**　Two guests comparing a short stay need to match a map pin to the total for their dates.

**体验目标**　圆角房源卡联动地图，返回时保留日期、人数和总价。

Both images show the result of **Map view**. 两版在同一步截图，其他操作见下方试走路径。

Give both listings the same nightly price basis. Keep the stay total, dates and selected pin together when moving to the map.

**Base example · 基础示例**　`Map view` → `Pin 12 selected`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airbnb-design.png)

**Same action · 同一步操作**　`Map view` → `Pin 12 selected`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airbnb-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Airbnb · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png) | [![Airbnb · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Map view</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip details**，按 Esc 返回，核对操作结果是否保留。

展开每晚均价，切地图找 12 号房源，再回列表核对人数与两晚总价。

`Show nightly average` → `Map view` → `Return to list`

**UX.md**　`Show nightly average` → `$140 / night`　·　Undo / 返回　`Totals only`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-airbnb) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L1) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Meta · 硬件兼容性比较

**Compare device compatibility**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/meta/UX.md)

**User journey · 用户旅程**　A customer with an existing dock needs to check a second-generation device before choosing an accessory.

**体验目标**　产品大图下对齐兼容规格，切换代际后解释配件适用性。

Both images show the result of **Generation 2**. 两版在同一步截图，其他操作见下方试走路径。

Place a connector matrix under the product image. Highlight the selected generation while leaving the alternative visible for comparison.

**Base example · 基础示例**　`Generation 2` → `Adapter required`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/meta-design.png)

**Same action · 同一步操作**　`Generation 2` → `Adapter required`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/meta-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Meta · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png) | [![Meta · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Generation 2</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Product guide**，按 Esc 返回，核对操作结果是否保留。

对照接口再切第二代，找出转接需求，切回第一代复核。

`Compare connectors` → `Generation 2` → `Generation 1`

**UX.md**　`Compare connectors` → `Studio II · Adapter`　·　Undo / 返回　`Close matrix`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L19)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-meta) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L13) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## mydealz · 优惠有效性核对

**Check whether an offer still applies**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/mydealz/UX.md)

**User journey · 用户旅程**　A bargain hunter needs to distinguish community interest from a currently usable promotion.

**体验目标**　白色信息卡分开展示热度和有效性，过期保留评价并移除兑换入口。

Both images show the result of **Expire offer**. 两版在同一步截图，其他操作见下方试走路径。

Separate historic votes from current eligibility. Keep the conditions readable after expiry and remove any suggestion of redemption.

**Base example · 基础示例**　`Expire offer` → `Offer ended`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mydealz-design.png)

**Same action · 同一步操作**　`Expire offer` → `Offer ended`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mydealz-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![mydealz · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png) | [![mydealz · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Expire offer</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Offer terms**，按 Esc 返回，核对操作结果是否保留。

先核对会员要求，让优惠过期，再回到有效状态复核可用性。

`Check eligibility` → `Expire offer` → `View active offer`

**UX.md**　`Check eligibility` → `Membership required`　·　Undo / 返回　`Hide eligibility`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L42)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L24) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Nike · 鞋款尺码筛选

**Find an available shoe size**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/nike/UX.md)

**User journey · 用户旅程**　A runner committed to EU 42 wants a color change without silently changing shoe size.

**体验目标**　中性商品区联动尺码和配色，组合缺货时阻止误加购。

Both images show the result of **Sunset**. 两版在同一步截图，其他操作见下方试走路径。

Let shoppers pin their size before exploring colors. Show the exact in-stock combination and a direct way back from the unavailable finish.

**Base example · 基础示例**　`Sunset` → `Size 42 unavailable`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nike-design.png)

**Same action · 同一步操作**　`Sunset` → `Size 42 unavailable`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nike-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Nike · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png) | [![Nike · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Sunset</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Product details**，按 Esc 返回，核对操作结果是否保留。

查 42 码库存，换到日落色，找到有货配色并切回。

`Find EU 42 colors` → `Sunset` → `Slate`

**UX.md**　`Find EU 42 colors` → `Slate · Available`　·　Undo / 返回　`Hide stock by color`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L57)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nike) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L37) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts) · [↑ Index · 目录](#user-content-examples)

## Saint Laurent · 服装细节查看

**Inspect garment details**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/ysl/UX.md)

**User journey · 用户旅程**　A shopper wants to inspect the fabric of a saved jacket without losing size or finish.

**体验目标**　方正留白让服装图优先，放大控件避开细节，关闭后保留尺码配色。

Both images show the result of **Inspect weave**. 两版在同一步截图，其他操作见下方试走路径。

Keep a minimal fitting note below the image. Carry color and size into the fabric inspection without covering the weave.

**Base example · 基础示例**　`Inspect weave` → `Linen detail`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ysl-design.png)

**Same action · 同一步操作**　`Inspect weave` → `Linen detail`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ysl-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Saint Laurent · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png) | [![Saint Laurent · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Inspect weave</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Garment details**，按 Esc 返回，核对操作结果是否保留。

记住当前造型，进入面料细节，回到外套，核对颜色与尺码后取消记录。

`Remember this look` → `Inspect weave` → `Back to jacket` → `Forget look`

**UX.md**　`Remember this look` → `Look 08 saved`　·　Undo / 返回　`Forget look`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L109)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ysl) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L49) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Shopify · 店铺主题试装

**Preview a storefront theme**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/shopify/UX.md)

**User journey · 用户旅程**　A merchant wants to see a long title on a phone while trying a theme that is still unpublished.

**体验目标**　深色画廊选主题，浅色预览验证真实商品长度，试装不改变线上主题。

Both images show the result of **Try Studio**. 两版在同一步截图，其他操作见下方试走路径。

Test long product names in a phone-width storefront before publishing. Preserve the live theme label outside the constrained preview.

**Base example · 基础示例**　`Try Studio` → `Unpublished draft`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/shopify-design.png)

**Same action · 同一步操作**　`Try Studio` → `Unpublished draft`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/shopify-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Shopify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png) | [![Shopify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Try Studio</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Store settings**，按 Esc 返回，核对操作结果是否保留。

试装 Studio，切到手机宽度检查长标题，离开预览核对线上主题。

`Try Studio` → `Preview phone` → `Fit storefront` → `Leave preview`

**UX.md**　`Preview phone` → `Phone · 320 px`　·　Undo / 返回　`Fit storefront`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L72)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-shopify) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L65) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Starbucks · 自取饮品定制

**Customize a pickup order**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/starbucks/UX.md)

**User journey · 用户旅程**　A commuter changing pickup stores wants to retain the drink details while identifying the unavailable ingredient.

**体验目标**　暖白分组定制饮品，绿色摘要保留门店与规格，切店只提示失效选项。

Both images show the result of **Central station**. 两版在同一步截图，其他操作见下方试走路径。

Summarize the drink separately from store availability. If the milk becomes unavailable, interrupt review while preserving the compatible choices.

**Base example · 基础示例**　`Central station` → `Oat drink unavailable`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/starbucks-design.png)

**Same action · 同一步操作**　`Central station` → `Oat drink unavailable`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/starbucks-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Starbucks · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png) | [![Starbucks · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Central station</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Drink details**，按 Esc 返回，核对操作结果是否保留。

打开饮品摘要，更换到车站门店，核对规格与冰量，返回原店。

`Review drink` → `Central station` → `West end`

**UX.md**　`Review drink` → `West end · Grande`　·　Undo / 返回　`Edit drink`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L90)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-starbucks) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L79) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
