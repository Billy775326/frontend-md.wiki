**Binance · 行情自选观察**

**Monitor a market watchlist**　Keep the watched instrument fixed. Compare quote timestamps directly so readers can distinguish a stale row from a market move. 固定关注标的，比较两行更新时间，暂停后用文字标出时间差。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　当前选择的报价与另一行是否同样新鲜？指出落后的时间，恢复更新后再查一次。

<a name="example-binance"></a>

**Same action · 同一步操作**　`Pause updates` → `Delayed`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png" width="49%" align="top" alt="Binance · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png" width="49%" align="top" alt="Binance · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design.png" width="100%" align="top" alt="Binance · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/binance-design-ux.png" width="100%" align="top" alt="Binance · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-binance)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Market watch**
>
> Inspect one quote while the rest of the watchlist continues to update.

**Base example · 基础示例**　`Pause updates` → `Delayed`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Pair | Last quote | As of
ALP / USD | 12.40 | 10:01 · Delayed
BRK / USD | 42.36 | 10:02
ALP selected
Resume feed
Fictional instruments · Simulation
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/binance/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/binance-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L1)

**Visual reference · 视觉参考**　A bright yellow signal on near-black surfaces draws attention within dense numerical rows.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　黑底用黄色定位关注项，数据延迟显示时间，更新不打乱当前行。

**Same action · 同一步操作**　`Pause updates` → `Delayed`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Compare timestamps
Pair | Last quote | As of
ALP / USD | 12.40 | 10:01 · Delayed
BRK / USD | 42.36 | 10:02
BRK quote · ALP still at 10:01
42.20
42.36
ALP selected
Resume feed
Fictional instruments · Simulation
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/binance/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/binance-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An observer needs to identify which of two simulated quotes is stale without losing the selected row.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#binance`

Reset before each trial. Keep the steps within a trial together. Open **Feed settings** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Feed settings**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　暂停更新，对照两行时间，再恢复并核对延迟标志。

`Pause updates` → `Compare timestamps` → `Resume feed`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Compare timestamps` → `Quotes aligned`　·　Undo / 返回　`Hide timing`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide timing
Quotes aligned · 10:01
Pair | Last quote | As of
ALP / USD | 12.40 | 10:01
BRK / USD | 42.20 | 10:01
ALP selected
Pause updates
Fictional instruments · Simulation
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Live updates · 实时变化](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/live.md)　Hold the yellow watch selection in place during price updates. Reorder on an explicit sort, then follow the symbol through the move.

行情刷新不移行，主动重排后焦点跟随交易对。

Use emphasis for the watched instrument and align timestamps with values. Mark delayed rows explicitly.

**Trade-off · 取舍**　A continuously resorted grid moves targets beneath the pointer.

**Check in your project · 项目验收**　Freeze one feed and update another. The stale row keeps its timestamp and position.

**Study prompt · 用户验证**　For a live arrivals board separate data age from selection. Ask which row trails and by how much.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-binance) · [Chase →](https://github.com/Billy775326/frontend-md/wiki/Example-chase)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/binance.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L677) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

[↑ Compare · 返回对照图](#user-content-example-binance)
