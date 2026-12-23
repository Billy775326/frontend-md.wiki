[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# E-commerce & Retail · 电商与零售

<a name="examples"></a>

[Airbnb](#user-content-example-airbnb) · [Meta](#user-content-example-meta) · [mydealz](#user-content-example-mydealz) · [Nike](#user-content-example-nike) · [Saint Laurent](#user-content-example-ysl) · [Shopify](#user-content-example-shopify) · [Starbucks](#user-content-example-starbucks)

<details>
<summary>All 7 walkthroughs · 按任务打开完整案例（7）</summary>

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

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-airbnb"></a>

## Airbnb · 住宿候选比较

**Shortlist accommodation**　·　`Map view` → `Pin 12 selected`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png" width="49%" align="top" alt="Airbnb · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png" width="49%" align="top" alt="Airbnb · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png" width="100%" align="top" alt="Airbnb · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png" width="100%" align="top" alt="Airbnb · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-airbnb)

</details>

Give both listings the same nightly price basis. Keep the stay total, dates and selected pin together when moving to the map. 两晚总价旁可切换均价，打开地图后保留日期、人数、选中房源和总价。

<details>
<summary>Try both pages · 试一试　Map view</summary>

Two guests comparing a short stay need to match a map pin to the total for their dates.

圆角房源卡联动地图，返回时保留日期、人数和总价。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip details**，按 Esc 返回，核对操作结果是否保留。

展开每晚均价，切地图找 12 号房源，再回列表核对人数与两晚总价。

`Show nightly average` → `Map view` → `Return to list`

**UX.md**　`Show nightly average` → `$140 / night`　·　Undo / 返回　`Totals only`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L1)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-airbnb) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/airbnb/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-meta"></a>

## Meta · 硬件兼容性比较

**Compare device compatibility**　·　`Generation 2` → `Adapter required`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png" width="49%" align="top" alt="Meta · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png" width="49%" align="top" alt="Meta · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design.png" width="100%" align="top" alt="Meta · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-design-ux.png" width="100%" align="top" alt="Meta · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-meta)

</details>

Place a connector matrix under the product image. Highlight the selected generation while leaving the alternative visible for comparison. 在产品图下按代际对齐充电底座接口，换代时高亮当前行并提示所需转接件。

<details>
<summary>Try both pages · 试一试　Generation 2</summary>

A customer with an existing dock needs to check a second-generation device before choosing an accessory.

产品大图下对齐兼容规格，切换代际后解释配件适用性。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Product guide**，按 Esc 返回，核对操作结果是否保留。

对照接口再切第二代，找出转接需求，切回第一代复核。

`Compare connectors` → `Generation 2` → `Generation 1`

**UX.md**　`Compare connectors` → `Studio II · Adapter`　·　Undo / 返回　`Close matrix`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L13)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L19)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-meta) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/meta/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mydealz"></a>

## mydealz · 优惠有效性核对

**Check whether an offer still applies**　·　`Expire offer` → `Offer ended`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png" width="49%" align="top" alt="mydealz · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png" width="49%" align="top" alt="mydealz · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png" width="100%" align="top" alt="mydealz · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png" width="100%" align="top" alt="mydealz · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mydealz)

</details>

Separate historic votes from current eligibility. Keep the conditions readable after expiry and remove any suggestion of redemption. 把历史票数和当前资格分开，过期后保留条件和评价，移除可兑换暗示。

<details>
<summary>Try both pages · 试一试　Expire offer</summary>

A bargain hunter needs to distinguish community interest from a currently usable promotion.

白色信息卡分开展示热度和有效性，过期保留评价并移除兑换入口。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Offer terms**，按 Esc 返回，核对操作结果是否保留。

先核对会员要求，让优惠过期，再回到有效状态复核可用性。

`Check eligibility` → `Expire offer` → `View active offer`

**UX.md**　`Check eligibility` → `Membership required`　·　Undo / 返回　`Hide eligibility`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L24)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L42)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/mydealz/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-nike"></a>

## Nike · 鞋款尺码筛选

**Find an available shoe size**　·　`Sunset` → `Size 42 unavailable`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png" width="49%" align="top" alt="Nike · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png" width="49%" align="top" alt="Nike · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design.png" width="100%" align="top" alt="Nike · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-design-ux.png" width="100%" align="top" alt="Nike · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nike)

</details>

Let shoppers pin their size before exploring colors. Show the exact in-stock combination and a direct way back from the unavailable finish. 先锁定尺码，再对比两种配色的库存。选到缺货组合时可直接回到同尺码有货款。

<details>
<summary>Try both pages · 试一试　Sunset</summary>

A runner committed to EU 42 wants a color change without silently changing shoe size.

中性商品区联动尺码和配色，组合缺货时阻止误加购。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Product details**，按 Esc 返回，核对操作结果是否保留。

查 42 码库存，换到日落色，找到有货配色并切回。

`Find EU 42 colors` → `Sunset` → `Slate`

**UX.md**　`Find EU 42 colors` → `Slate · Available`　·　Undo / 返回　`Hide stock by color`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L37)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L57)

[05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-nike) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/nike/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-ysl"></a>

## Saint Laurent · 服装细节查看

**Inspect garment details**　·　`Inspect weave` → `Linen detail`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png" width="49%" align="top" alt="Saint Laurent · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png" width="49%" align="top" alt="Saint Laurent · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design.png" width="100%" align="top" alt="Saint Laurent · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-design-ux.png" width="100%" align="top" alt="Saint Laurent · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ysl)

</details>

Keep a minimal fitting note below the image. Carry color and size into the fabric inspection without covering the weave. 把试穿记录放在照片外，切换织物细节时保留色号和尺码。

<details>
<summary>Try both pages · 试一试　Inspect weave</summary>

A shopper wants to inspect the fabric of a saved jacket without losing size or finish.

方正留白让服装图优先，放大控件避开细节，关闭后保留尺码配色。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Garment details**，按 Esc 返回，核对操作结果是否保留。

记住当前造型，进入面料细节，回到外套，核对颜色与尺码后取消记录。

`Remember this look` → `Inspect weave` → `Back to jacket` → `Forget look`

**UX.md**　`Remember this look` → `Look 08 saved`　·　Undo / 返回　`Forget look`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L49)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L109)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-ysl) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/ysl/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-shopify"></a>

## Shopify · 店铺主题试装

**Preview a storefront theme**　·　`Try Studio` → `Unpublished draft`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png" width="49%" align="top" alt="Shopify · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png" width="49%" align="top" alt="Shopify · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design.png" width="100%" align="top" alt="Shopify · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-design-ux.png" width="100%" align="top" alt="Shopify · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-shopify)

</details>

Test long product names in a phone-width storefront before publishing. Preserve the live theme label outside the constrained preview. 用真实长度的商品名检查窄屏换行，切换草稿时线上主题标记始终留在预览外。

<details>
<summary>Try both pages · 试一试　Try Studio</summary>

A merchant wants to see a long title on a phone while trying a theme that is still unpublished.

深色画廊选主题，浅色预览验证真实商品长度，试装不改变线上主题。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Store settings**，按 Esc 返回，核对操作结果是否保留。

试装 Studio，切到手机宽度检查长标题，离开预览核对线上主题。

`Try Studio` → `Preview phone` → `Fit storefront` → `Leave preview`

**UX.md**　`Preview phone` → `Phone · 320 px`　·　Undo / 返回　`Fit storefront`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L65)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L72)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-shopify) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/shopify/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-starbucks"></a>

## Starbucks · 自取饮品定制

**Customize a pickup order**　·　`Central station` → `Oat drink unavailable`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png" width="49%" align="top" alt="Starbucks · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png" width="49%" align="top" alt="Starbucks · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design.png" width="100%" align="top" alt="Starbucks · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-design-ux.png" width="100%" align="top" alt="Starbucks · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-starbucks)

</details>

Summarize the drink separately from store availability. If the milk becomes unavailable, interrupt review while preserving the compatible choices. 切店后复核饮品，保留杯型和冰量，缺货时明确需要重新选奶或门店。

<details>
<summary>Try both pages · 试一试　Central station</summary>

A commuter changing pickup stores wants to retain the drink details while identifying the unavailable ingredient.

暖白分组定制饮品，绿色摘要保留门店与规格，切店只提示失效选项。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Drink details**，按 Esc 返回，核对操作结果是否保留。

打开饮品摘要，更换到车站门店，核对规格与冰量，返回原店。

`Review drink` → `Central station` → `West end`

**UX.md**　`Review drink` → `West end · Grande`　·　Undo / 返回　`Edit drink`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L79)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L90)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-starbucks) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/starbucks/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
