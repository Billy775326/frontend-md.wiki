[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Coinbase · 资产变动核对

**Review asset activity**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Asset activity**
>
> Track an incoming transfer separately from the settled balance.

**Base example · 基础示例**　`Complete transfer` → `Settled balance · 8`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sample asset · AUR
Wallet 19
Settled balance · 8 AUR
Reference | Amount | State
TR-907 | +3 AUR | Complete
Replay pending status
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/coinbase-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/coinbase/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L27)

[![Coinbase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png)

**Visual reference · 视觉参考**　White surfaces and a single blue accent leave room for transaction detail.

## DESIGN.md + UX.md

Reconcile the balance by transaction ID. Move the transfer from pending to settled only once and show the arithmetic on the receipt. 打开同一流水凭据，待入账金额单列，完成后核对余额只增加一次。

**UX.md**　`View TR-907 receipt` → `Pending · 3 AUR`　·　Undo / 返回　`Close receipt`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sample asset · AUR
Wallet 19
Settled balance · 5 AUR
Reference | Amount | State
TR-907 | +3 AUR | Pending
Complete transfer
Close receipt
TR-907 · Wallet 19
Pending · 3 AUR · Settled amount unchanged
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/coinbase-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/coinbase/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L35)

[![Coinbase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#coinbase`

Choose a version and reset before each action. Open **Wallet details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Wallet details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Group activity by asset with unit and timestamp attached to every amount. Open a read-only receipt from the reference.

白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

**Trade-off · 取舍**　Combining balances and pending changes into one number obscures status.

**Check in your project · 项目验收**　Open a pending item, then complete it in the fixture. The same reference updates once.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/coinbase.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L693) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Chase](https://github.com/Billy775326/frontend-md/wiki/Example-chase) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Kraken →](https://github.com/Billy775326/frontend-md/wiki/Example-kraken)
