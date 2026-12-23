[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# E-commerce & Retail · 电商与零售

<a name="examples"></a>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Airbnb](https://github.com/Billy775326/frontend-md/wiki/Example-airbnb) | Shortlist accommodation · 住宿候选比较 |
| [Meta](https://github.com/Billy775326/frontend-md/wiki/Example-meta) | Compare device compatibility · 硬件兼容性比较 |
| [mydealz](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz) | Check whether an offer still applies · 优惠有效性核对 |
| [Nike](https://github.com/Billy775326/frontend-md/wiki/Example-nike) | Find an available shoe size · 鞋款尺码筛选 |
| [Saint Laurent](https://github.com/Billy775326/frontend-md/wiki/Example-ysl) | Inspect garment details · 服装细节查看 |
| [Shopify](https://github.com/Billy775326/frontend-md/wiki/Example-shopify) | Preview a storefront theme · 店铺主题试装 |
| [Starbucks](https://github.com/Billy775326/frontend-md/wiki/Example-starbucks) | Customize a pickup order · 自取饮品定制 |

The first frame illustrates a fictional problem. Open any image to enlarge it. 首图是模拟反例，点击图片可放大。

## Airbnb · 住宿候选比较

**Shortlist accommodation**

A map hides trip totals · 地图缺少入住范围与总价

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Airbnb · A map hides trip totals](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-before.png) | ![Airbnb · Map view](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-ui.png) | ![Airbnb · Pin 12 selected](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-ux.png) |

**Try · 试一试**　`Map view` → `Pin 12 selected`

Keep dates and guests visible above results. Link a saved card to its map marker and stay total.

圆角房源卡联动地图，返回时保留日期、人数和总价。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-airbnb) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Meta · 硬件兼容性比较

**Compare device compatibility**

No generation compatibility · 展示设备却未注明适配代际

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Meta · No generation compatibility](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-before.png) | ![Meta · Generation 2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-ui.png) | ![Meta · Adapter required](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/meta-ux.png) |

**Try · 试一试**　`Generation 2` → `Adapter required`

Start from a device family and expose compatibility fields in a shared grid. Keep the selected accessory visible.

产品大图下对齐兼容规格，切换代际后解释配件适用性。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-meta) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## mydealz · 优惠有效性核对

**Check whether an offer still applies**

Popularity looks like availability · 热度无法说明优惠是否有效

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![mydealz · Popularity looks like availability](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-before.png) | ![mydealz · Expire offer](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-ui.png) | ![mydealz · Offer ended](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-ux.png) |

**Try · 试一试**　`Expire offer` → `Offer ended`

Keep merchant, conditions and expiry on the card. Separate community opinion from verified availability.

白色信息卡分开展示热度和有效性，过期保留评价并移除兑换入口。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mydealz) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Nike · 鞋款尺码筛选

**Find an available shoe size**

Stock ignores size and finish · 库存未关联配色和尺码

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Nike · Stock ignores size and finish](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-before.png) | ![Nike · Sunset](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-ui.png) | ![Nike · Size 42 unavailable](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nike-ux.png) |

**Try · 试一试**　`Sunset` → `Size 42 unavailable`

Show size availability beside each selected color. Keep the size guide within reach of the selector.

中性商品区联动尺码和配色，组合缺货时阻止误加购。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nike) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts) · [↑ Index · 目录](#user-content-examples)

## Saint Laurent · 服装细节查看

**Inspect garment details**

Detail view loses the selected size · 细节页不保留尺码

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Saint Laurent · Detail view loses the selected size](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-before.png) | ![Saint Laurent · Inspect weave](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-ui.png) | ![Saint Laurent · Linen detail](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ysl-ux.png) |

**Try · 试一试**　`Inspect weave` → `Linen detail`

Put zoom and material information outside the garment image. Retain the chosen size while examining alternate views.

方正留白让服装图优先，放大控件避开细节，关闭后保留尺码配色。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ysl) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Shopify · 店铺主题试装

**Preview a storefront theme**

Preview and live theme look alike · 试装与线上主题缺少区分

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Shopify · Preview and live theme look alike](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-before.png) | ![Shopify · Try Studio](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-ui.png) | ![Shopify · Unpublished draft](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/shopify-ux.png) |

**Try · 试一试**　`Try Studio` → `Unpublished draft`

Separate theme browsing from previewing the merchant's own inventory. Label the live theme and the draft throughout.

深色画廊选主题，浅色预览验证真实商品长度，试装不改变线上主题。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-shopify) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Starbucks · 自取饮品定制

**Customize a pickup order**

Store choice hides substitutions · 更换门店时看不到已选配料

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Starbucks · Store choice hides substitutions](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-before.png) | ![Starbucks · Central station](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-ui.png) | ![Starbucks · Oat drink unavailable](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/starbucks-ux.png) |

**Try · 试一试**　`Central station` → `Oat drink unavailable`

Keep size, substitutions and selected store in a running order summary. Explain unavailable options after store changes.

暖白分组定制饮品，绿色摘要保留门店与规格，切店只提示失效选项。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-starbucks) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
