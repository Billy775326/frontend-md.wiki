[Gallery · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [Index · 查找案例](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

[WMS](https://github.com/Billy775326/frontend-md/wiki/Gallery-workflow-WMS) / Warehouse clerk · 仓管员

# WMS / Transfer validation · 调拨预留与确认

> When does validation take priority over reservation? · 何时应突出确认调拨而非预留？

**Role · 岗位**　Warehouse clerk · 仓管员　　**Design language · 设计语言**　Order header · 单据状态栏

**Same action · 同一步操作**　Inspect reservation · 查看预留步骤

<a name="pair"></a>

<a name="pair-pick"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png" width="49%" align="top" alt="Transfer validation · 调拨预留与确认 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png" width="49%" align="top" alt="Transfer validation · 调拨预留与确认 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png" width="100%" align="top" alt="Transfer validation · 调拨预留与确认 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png" width="100%" align="top" alt="Transfer validation · 调拨预留与确认 · DESIGN.md + UX.md"></picture>

[↑ Back · 回到缩略图](#user-content-pair-pick)

</details>

**DESIGN.md**　Pair the transfer direction with a reservation control before validation. · 在调拨方向下方选择是否预留，再确认移动。

**DESIGN.md + UX.md**　Distinguish reserving stock from validating a move. · 区分预留库存与确认移动。

**Try it · 试一试**　Reserve 12 units. Verify that no stock moves until validation, then undo the transfer. · 预留 12 件。确认调拨前移动量应为零，确认后撤销。

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#pick` · Transfer validation · 调拨预留与确认

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/demo.js)

## Reference project · 参考项目

[Odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-09-16](https://github.com/odoo/odoo/commit/14313fc90a302259ea85e0bec5fb0a70eedf306d) · [Reference · 项目参考](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db)

**More in WMS · 同类案例**　[Barcode picking · 扫码拣货](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scan) · [Transfer completion · 调拨完结](https://github.com/Billy775326/frontend-md/wiki/Enterprise-stock) · [Outbound picking · 出库拣货分配](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms)
