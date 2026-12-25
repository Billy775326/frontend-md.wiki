**Coinbase · 资产变动核对**

**Review asset activity**　Reconcile the balance by transaction ID. Move the transfer from pending to settled only once and show the arithmetic on the receipt. 打开同一流水凭据，待入账金额单列，完成后核对余额只增加一次。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　待处理的三单位到账后，账面有多少？为什么不能把收据金额再加一次？

<a name="example-coinbase"></a>

**Same action · 同一步操作**　`Complete transfer` → `Settled balance · 8`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png" width="49%" align="top" alt="Coinbase · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png" width="49%" align="top" alt="Coinbase · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design.png" width="100%" align="top" alt="Coinbase · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/coinbase-design-ux.png" width="100%" align="top" alt="Coinbase · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-coinbase)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/coinbase/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/coinbase-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L27)

**Visual reference · 视觉参考**　White surfaces and a single blue accent leave room for transaction detail.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白底按资产分组，待处理与已完成分开，凭据随同一标识更新。

**Same action · 同一步操作**　`Complete transfer` → `Settled balance · 8`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sample asset · AUR
Wallet 19
Settled balance · 8 AUR
Reference | Amount | State
TR-907 | +3 AUR | Complete
Earlier balance
5 AUR
TR-907
+3 AUR
Settled balance
8 AUR
Replay pending status
View TR-907 receipt
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/coinbase/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/coinbase-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L35)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A wallet owner wants to reconcile a pending transfer with the settled balance exactly once.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#coinbase`

Reset before each trial. Keep the steps within a trial together. Open **Wallet details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Wallet details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先看待处理凭据，完成转账模拟，核对同一编号和余额，再重放。

`View TR-907 receipt` → `Complete transfer` → `Replay pending status`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L19)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Live updates · 实时变化](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/live.md)　Update one pending asset receipt in place. A separate settlement identifier needs a linked history so duplicate-looking amounts stay distinguishable.

同一凭据原位更新，独立结算号需关联历史。

Group activity by asset with unit and timestamp attached to every amount. Open a read-only receipt from the reference.

**Trade-off · 取舍**　Combining balances and pending changes into one number obscures status.

**Check in your project · 项目验收**　Open a pending item, then complete it in the fixture. The same reference updates once.

**Study prompt · 用户验证**　For reward credits reconcile by transaction ID. Ask whether the same three units should be added again.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Chase](https://github.com/Billy775326/frontend-md/wiki/Example-chase) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-coinbase) · [Kraken →](https://github.com/Billy775326/frontend-md/wiki/Example-kraken)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/coinbase.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L693) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-coinbase)
