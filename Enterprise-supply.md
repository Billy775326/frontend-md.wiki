[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　frePPLe · Purchase order status · 采购计划与入库](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scm)

# SCM / Odoo · Replenishment rules · 补货规则

> Can a planner change the suggested order quantity?　计划员能否改写建议订购量？

[odoo/odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-08-19](https://github.com/odoo/odoo/commit/5d739f24054bdb894239c21bef0c89820d3c6567) · [Project reference · 项目参考](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db)

**Reading order · 阅读顺序**　Compare on-hand and forecast stock before the minimum and maximum bands.　先比较在手与预测库存，再看补货上下限。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design.png" width="49%" align="top" alt="Odoo · Replenishment rules · 补货规则 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux.png" width="49%" align="top" alt="Odoo · Replenishment rules · 补货规则 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design.png" width="100%" align="top" alt="Odoo · Replenishment rules · 补货规则 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux.png" width="100%" align="top" alt="Odoo · Replenishment rules · 补货规则 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Forecast　预测风险

A warning links to forecast information for future receipts.　未来到货造成的过量风险可从警告进入预测报告。

[stock_orderpoint_views.xml · L36–45](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/stock/views/stock_orderpoint_views.xml#L36-L45)　`qty_on_hand` `qty_forecast` `unwanted_replenish`

### Override　手动覆盖

Automatic mode makes order quantity read-only.　自动模式下订购量只读。

[stock_orderpoint_views.xml · L46–54](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/stock/views/stock_orderpoint_views.xml#L46-L54)　`product_min_qty` `product_max_qty` `qty_to_order` `trigger`

### Order　订购与暂缓

Ordering depends on quantity and snoozing on manual mode.　订购入口检查数量，暂缓入口检查手动模式。

[stock_orderpoint_views.xml · L58–63](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/stock/views/stock_orderpoint_views.xml#L58-L63)　`action_replenish` `action_orderpoint_snooze` `manual`

## UX proposals · 体验建议

**Forecast　预测风险**　Keep outstanding receipts visible before ordering.　下单前就近展示未到货背景。

**Override　手动覆盖**　Explain the active rule beside the locked quantity.　锁定数量时标明当前补货规则。

**Order　订购与暂缓**　Make postponement scope explicit before leaving the queue.　暂缓前说明哪些规则将离开待办。

**Verify in source · 源码复核**　Compare the quantity lock with the snooze condition.　比较数量锁定和暂缓条件。

**Scope · 边界**　No demand forecast or purchase quantity is provided.　没有提供实际需求预测和采购量。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　frePPLe · Purchase order status · 采购计划与入库](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scm)
