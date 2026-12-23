[Gallery · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [Index · 查找案例](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

[WMS](https://github.com/Billy775326/frontend-md/wiki/Gallery-workflow-WMS) / Picker · 拣货员

# WMS / Outbound picking · 出库拣货分配

> Which lot has enough stock to fill the requested quantity? · 哪个批次有足够的可用库存满足拣货数量？

**Role · 岗位**　Picker · 拣货员　　**Design language · 设计语言**　Allocation sheet · 批次分配表

**Same action · 同一步操作**　Edit lot allocation · 修改批次分配

<a name="pair"></a>

<a name="pair-wms"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png" width="49%" align="top" alt="Outbound picking · 出库拣货分配 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png" width="49%" align="top" alt="Outbound picking · 出库拣货分配 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png" width="100%" align="top" alt="Outbound picking · 出库拣货分配 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png" width="100%" align="top" alt="Outbound picking · 出库拣货分配 · DESIGN.md + UX.md"></picture>

[↑ Back · 回到缩略图](#user-content-pair-wms)

</details>

**DESIGN.md**　Compare lots, expiry and available units in the stock table, then edit the allocation below. · 在库存表比较批次、效期和可用数量，再在下方调整分配。

**DESIGN.md + UX.md**　Keep lot and expiry aligned with the quantity editor. · 在改数量时保持批次和效期对齐。

**Try it · 试一试**　Switch to B-08. Four exceeds the available three. Enter three, save and undo without losing the lot. · 切到 B-08。原数量 4 超过可用量 3。改成 3 保存，撤销后保留批次。

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#wms` · Outbound picking · 出库拣货分配

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/demo.js)

## Reference project · 参考项目

[OpenBoxes · dcec6a79](https://github.com/openboxes/openboxes/tree/dcec6a798b754bd73d0311040bb408cc74aa2e08) · [File change · 文件变更 2026-02-02](https://github.com/openboxes/openboxes/commit/df6a007b722e505ecc19fffe43dea522d00433ba) · [Reference · 项目参考](https://help.openboxes.com/article/74-outbound-shipment-page-by-page-pick)

**More in WMS · 同类案例**　[Transfer validation · 调拨预留与确认](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick) · [Barcode picking · 扫码拣货](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scan) · [Transfer completion · 调拨完结](https://github.com/Billy775326/frontend-md/wiki/Enterprise-stock)
