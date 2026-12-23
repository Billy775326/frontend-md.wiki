[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Binance · 行情自选观察

**Monitor a market watchlist**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/binance/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L677) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L1)

## DESIGN.md

**Visual reference · 视觉参考**　A bright yellow signal on near-black surfaces draws attention within dense numerical rows.

The main task comes first. **Feed settings** follows below. 主任务在上，相关资料在页面下方。

[![Binance · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Feed settings nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Feed settings。无匹配时可清除条件，恢复原列表。

[![Binance · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#binance`

`Pause updates` → `Delayed`

Open **Feed settings** and press Esc to return. In the UX version, inspect **Currency** alongside your work. Try **Focus** to hide the panel.

打开 **Feed settings**，按 Esc 返回。切到第二版，可在工作区旁核对 **Currency**，再点 **Focus** 收起资料区。

## Review · 设计评审

Use emphasis for the watched instrument and align timestamps with values. Mark delayed rows explicitly.

黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

**Trade-off · 取舍**　A continuously resorted grid moves targets beneath the pointer.

**Check in your project · 项目验收**　Freeze one feed and update another. The stale row keeps its timestamp and position.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/binance.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

---

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Chase →](https://github.com/Billy775326/frontend-md/wiki/Example-chase)
