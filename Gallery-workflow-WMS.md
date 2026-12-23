**Warehouse Management Systems (WMS) · 仓储管理系统**

Warehouse staff allocate lots, pick items by barcode and verify inventory transfers.

仓储人员分配批次、扫码拣货，并在调拨前后核对库存。

<a name="examples"></a>

## Contents · 目录

[Transfer validation · 调拨预留与确认](#user-content-example-pick) · [Barcode picking · 扫码拣货](#user-content-example-scan) · [Transfer completion · 调拨完结](#user-content-example-stock) · [Outbound picking · 出库拣货分配](#user-content-example-wms)

<details>
<summary>Workflows · 案例列表（4）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Odoo](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick) | Transfer validation · 调拨预留与确认 |
| [ERPNext](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scan) | Barcode picking · 扫码拣货 |
| [InvenTree](https://github.com/Billy775326/frontend-md/wiki/Enterprise-stock) | Transfer completion · 调拨完结 |
| [OpenBoxes](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms) | Outbound picking · 出库拣货分配 |

</details>

The images show the same action with fictional data. 两版截图采用相同的模拟数据，展示同一步操作。

<a name="example-pick"></a>

## Transfer validation · 调拨预留与确认

**Category · 类别**　Warehouse Management Systems (WMS) · 仓储管理系统

**Warehouse clerk · 仓管员**　·　Inspect reservation · 查看预留步骤

<a name="pair-pick"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-en.png" width="49%" align="top" alt="Transfer validation · 调拨预留与确认 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux-en.png" width="49%" align="top" alt="Transfer validation · 调拨预留与确认 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-en.png" width="100%" align="top" alt="Transfer validation · 调拨预留与确认 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux-en.png" width="100%" align="top" alt="Transfer validation · 调拨预留与确认 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-pick)

</details>

Distinguish reserving stock from validating a move. · 区分预留库存与确认移动。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-scan"></a>

## Barcode picking · 扫码拣货

**Category · 类别**　Warehouse Management Systems (WMS) · 仓储管理系统

**Picker · 拣货员**　·　Enable manual picking · 开启手动拣货

<a name="pair-scan"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-en.png" width="49%" align="top" alt="Barcode picking · 扫码拣货 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-ux-en.png" width="49%" align="top" alt="Barcode picking · 扫码拣货 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-en.png" width="100%" align="top" alt="Barcode picking · 扫码拣货 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-ux-en.png" width="100%" align="top" alt="Barcode picking · 扫码拣货 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-scan)

</details>

State whether scanning may add a row and where quantity goes. · 说明扫描能否新增行以及数量去向。

[ERPNext · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scan) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scan/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-stock"></a>

## Transfer completion · 调拨完结

**Category · 类别**　Warehouse Management Systems (WMS) · 仓储管理系统

**Warehouse clerk · 仓管员**　·　Inspect issued status · 查看已签发状态

<a name="pair-stock"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-en.png" width="49%" align="top" alt="Transfer completion · 调拨完结 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux-en.png" width="49%" align="top" alt="Transfer completion · 调拨完结 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-en.png" width="100%" align="top" alt="Transfer completion · 调拨完结 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux-en.png" width="100%" align="top" alt="Transfer completion · 调拨完结 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-stock)

</details>

Keep allocation context while showing when completion is possible. · 保留分配上下文并显示完结条件。

[InvenTree · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-stock) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/stock/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-wms"></a>

## Outbound picking · 出库拣货分配

**Category · 类别**　Warehouse Management Systems (WMS) · 仓储管理系统

**Picker · 拣货员**　·　Edit lot allocation · 修改批次分配

<a name="pair-wms"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-en.png" width="49%" align="top" alt="Outbound picking · 出库拣货分配 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux-en.png" width="49%" align="top" alt="Outbound picking · 出库拣货分配 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-en.png" width="100%" align="top" alt="Outbound picking · 出库拣货分配 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux-en.png" width="100%" align="top" alt="Outbound picking · 出库拣货分配 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-wms)

</details>

Keep lot and expiry aligned with the quantity editor. · 在改数量时保持批次和效期对齐。

[OpenBoxes · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/UX.md) · [↑ Index · 目录](#user-content-examples)

## See also · 参见

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)
