[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Coinbase · 资产变动核对

**Review asset activity**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/coinbase/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L693) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L27)

## DESIGN.md

**Visual reference · 视觉参考**　White surfaces and a single blue accent leave room for transaction detail.

The main task comes first. **Wallet details** follows below. 主任务在上，相关资料在页面下方。

[![Coinbase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png)

## DESIGN.md + UX.md

Compare records and inspect the relevant detail together. Keep the selected item when returning. 把对照数据和详情放在同一视野，返回时保留选择。

[![Coinbase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#coinbase`

`Complete transfer` → `Settled balance · 8`

Open **Wallet details** and press Esc to return. In the UX version, inspect **Wallet** alongside your work. Try **Focus** to hide the panel.

打开 **Wallet details**，按 Esc 返回。切到第二版，可在工作区旁核对 **Wallet**，再点 **Focus** 收起资料区。

## Review · 设计评审

Group activity by asset with unit and timestamp attached to every amount. Open a read-only receipt from the reference.

白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

**Trade-off · 取舍**　Combining balances and pending changes into one number obscures status.

**Check in your project · 项目验收**　Open a pending item, then complete it in the fixture. The same reference updates once.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/coinbase.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Chase](https://github.com/Billy775326/frontend-md/wiki/Example-chase) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Kraken →](https://github.com/Billy775326/frontend-md/wiki/Example-kraken)
