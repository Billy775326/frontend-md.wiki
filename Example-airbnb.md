**Airbnb · 住宿候选比较**

**Shortlist accommodation**　Give both listings the same nightly price basis. Keep the stay total, dates and selected pin together when moving to the map. 两晚总价旁可切换均价，打开地图后保留日期、人数、选中房源和总价。

[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　两人住两晚。请从地图回到刚才的房源，并分清每晚均价和整次住宿费用。

<a name="example-airbnb"></a>

**Same action · 同一步操作**　`Map view` → `Pin 12 selected`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png" width="49%" align="top" alt="Airbnb · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png" width="49%" align="top" alt="Airbnb · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png" width="100%" align="top" alt="Airbnb · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png" width="100%" align="top" alt="Airbnb · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-airbnb)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **A weekend away**
>
> Plan two nights near the lake and check the total against the location.

**Base example · 基础示例**　`Map view` → `Pin 12 selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
May 08 – 10
2 guests
Return to list
Hill house
Hill house · $280 total
Saved · #12
Pin 12
Pin 12 selected · $280
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/airbnb/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airbnb-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L1)

**Visual reference · 视觉参考**　Soft image cards, a pill search bar and a warm accent put photos and search context together.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　圆角房源卡联动地图，返回时保留日期、人数和总价。

**Same action · 同一步操作**　`Map view` → `Pin 12 selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hill house · May 08–10
2 nights
Guests
2
Stay total
$280
Show nightly average
2 nights · May 08–10
May 08 – 10
2 guests
Return to list
Hill house
Hill house · $280 total
Saved · #12
Pin 12
Pin 12 selected · $280
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/airbnb/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airbnb-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　Two guests comparing a short stay need to match a map pin to the total for their dates.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#airbnb`

Reset before each trial. Keep the steps within a trial together. Open **Trip details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trip details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　展开每晚均价，切地图找 12 号房源，再回列表核对人数与两晚总价。

`Show nightly average` → `Map view` → `Return to list`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/commerce.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Show nightly average` → `$140 / night`　·　Undo / 返回　`Totals only`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Totals only
2 nights · May 08–10
May 08 – 10
2 guests
Map view
Hill house
Hill house · $280 total · $140 / night
Saved · #12
Sunrise loft
Sunrise loft · $320 total · $160 / night
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Return to an item · 原位返回](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/return.md)　Let the map pin and rounded listing share one return target. When dates change, refresh the stay total before restoring the price comparison.

地图与卡片按房源返回，日期变化重算总价。

Keep dates and guests visible above results. Link a saved card to its map marker and stay total.

**Trade-off · 取舍**　A map-only picker hides comparable totals and keyboard navigation.

**Check in your project · 项目验收**　Select a marker then return to the list. The same property, dates and total are still in context.

**Study prompt · 用户验证**　In rental search keep mandatory fees in the trip total. Ask which number covers the full stay.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#user-content-example-airbnb) · [Meta →](https://github.com/Billy775326/frontend-md/wiki/Example-meta)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/airbnb.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L781) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-airbnb)
