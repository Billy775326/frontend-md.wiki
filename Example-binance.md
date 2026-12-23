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

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/binance/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L1)

**UX.md**　`Compare timestamps` → `Quotes aligned`　·　Undo / 返回　`Hide timing`

Keep the watched instrument fixed. Compare quote timestamps directly so readers can distinguish a stale row from a market move. 固定关注标的，比较两行更新时间，暂停后用文字标出时间差。

[![Binance · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#binance`

`Pause updates` → `Delayed`

Reset the UX version before trying the second image. **UX.md**　`Compare timestamps` → `Quotes aligned`　·　Undo / 返回　`Hide timing`

切换到第二版并重置，再按上面的操作复现右图。打开 **Feed settings**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use emphasis for the watched instrument and align timestamps with values. Mark delayed rows explicitly.

黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

**Trade-off · 取舍**　A continuously resorted grid moves targets beneath the pointer.

**Check in your project · 项目验收**　Freeze one feed and update another. The stale row keeps its timestamp and position.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/binance.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

---

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Chase →](https://github.com/Billy775326/frontend-md/wiki/Example-chase)
