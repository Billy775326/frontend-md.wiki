[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# Airbnb · 住宿候选比较

**Shortlist accommodation**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/airbnb/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L781) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L1)

## DESIGN.md

**Visual reference · 视觉参考**　Soft image cards, a pill search bar and a warm accent put photos and search context together.

The main task comes first. **Trip details** follows below. 主任务在上，相关资料在页面下方。

[![Airbnb · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/airbnb/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L1)

**UX.md**　`Show nightly average` → `$140 / night`　·　Undo / 返回　`Totals only`

Give both listings the same nightly price basis. Keep the stay total, dates and selected pin together when moving to the map. 两晚总价旁可切换均价，打开地图后保留日期、人数、选中房源和总价。

[![Airbnb · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airbnb-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#airbnb`

`Map view` → `Pin 12 selected`

Reset the UX version before trying the second image. **UX.md**　`Show nightly average` → `$140 / night`　·　Undo / 返回　`Totals only`

切换到第二版并重置，再按上面的操作复现右图。打开 **Trip details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep dates and guests visible above results. Link a saved card to its map marker and stay total.

圆角房源卡联动地图，返回时保留日期、人数和总价。

**Trade-off · 取舍**　A map-only picker hides comparable totals and keyboard navigation.

**Check in your project · 项目验收**　Select a marker then return to the list. The same property, dates and total are still in context.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/airbnb.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [Meta →](https://github.com/Billy775326/frontend-md/wiki/Example-meta)
