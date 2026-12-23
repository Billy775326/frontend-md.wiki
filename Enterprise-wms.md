[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　Odoo · Transfer validation · 调拨预留与确认](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick)

# WMS / OpenBoxes · Outbound picking · 出库拣货分配

> What must a picker check before changing a lot or refreshing the pick list?　拣货员换批次或刷新拣货单前应核对什么？

[openboxes/openboxes · dcec6a79](https://github.com/openboxes/openboxes/tree/dcec6a798b754bd73d0311040bb408cc74aa2e08) · [File change · 文件变更 2026-02-02](https://github.com/openboxes/openboxes/commit/df6a007b722e505ecc19fffe43dea522d00433ba) · [Project reference · 项目参考](https://help.openboxes.com/article/74-outbound-shipment-page-by-page-pick)

**Reading order · 阅读顺序**　Use the pick list for demand and the edit dialog for available stock. Align lot, expiry and bin across both surfaces.　拣货清单看需求，分配窗口看可用库存。两个视图的批次、效期和库位应按同一顺序排列。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png" width="49%" align="top" alt="OpenBoxes · Outbound picking · 出库拣货分配 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png" width="49%" align="top" alt="OpenBoxes · Outbound picking · 出库拣货分配 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png" width="100%" align="top" alt="OpenBoxes · Outbound picking · 出库拣货分配 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png" width="100%" align="top" alt="OpenBoxes · Outbound picking · 出库拣货分配 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Pick list　拣货清单

The list pairs demand with picked quantity. Bin display depends on location support.　清单并列需求量和已拣量，库位列随库位支持配置变化。

[PickPage.jsx · L68–159](https://github.com/openboxes/openboxes/blob/dcec6a798b754bd73d0311040bb408cc74aa2e08/src/js/components/stock-movement-wizard/outbound/PickPage.jsx#L68-L159)　`productCode` `lotNumber` `expirationDate` `binLocation` `quantityRequired` `quantityPicked`

### Edit allocation　修改分配

The dialog distinguishes on-hand, available and picked stock. Editing depends on available or previously picked quantity.　窗口区分在手、可用、已拣数量，能否填写与可用量及已有拣货量有关。

[EditPickModal.jsx · L64–134](https://github.com/openboxes/openboxes/blob/dcec6a798b754bd73d0311040bb408cc74aa2e08/src/js/components/stock-movement-wizard/modals/EditPickModal.jsx#L64-L134)　`lotNumber` `expirationDate` `binLocation` `quantityOnHand` `quantityAvailable` `quantityPicked`

### Refresh picks　重新分配

The refresh confirmation covers automatic picking across all items.　刷新确认涉及所有物料的重新自动拣货。

[PickPage.jsx · L724–741](https://github.com/openboxes/openboxes/blob/dcec6a798b754bd73d0311040bb408cc74aa2e08/src/js/components/stock-movement-wizard/outbound/PickPage.jsx#L724-L741)　`refresh`

## UX proposals · 体验建议

**Pick list　拣货清单**　Keep lot and expiry beside product code even when the bin column disappears.　隐藏库位后仍让批次、效期与产品编码一起换行，避免跨行误读。

**Edit allocation　修改分配**　Keep the selected lot visible while editing quantity and explain disabled rows in place.　改数量时固定显示批次与效期，在禁用行直接说明数量限制。

**Refresh picks　重新分配**　Name the full scope on the confirmation button and return to the edited lot on cancellation.　确认动作写清全部物料，取消后回到刚核对的批次，避免把刷新误当成单行操作。

**Verify in source · 源码复核**　Trace lot and expiry into the dialog and identify the scope of refresh.　从清单追踪批次与效期至分配窗口，并确认刷新影响范围。

**Scope · 边界**　No stock records, scanner integration or inventory updates are included.　这里没有接入真实库存、扫描设备或库存写入接口。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　Odoo · Transfer validation · 调拨预留与确认](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick)
