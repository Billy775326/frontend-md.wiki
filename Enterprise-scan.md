**Barcode picking · 扫码拣货**

Can a scan append an unplanned item? · 扫描能否增加计划外的物料？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Warehouse Management Systems (WMS) · 仓储管理系统

**Role · 岗位**　Picker · 拣货员　　**Design language · 设计语言**　Scan station · 扫码工作台

<a name="pair"></a>

**Same action · 同一步操作**　Enable manual picking · 开启手动拣货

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

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Put picking mode and quantity prompts near the scan target. · 拣货模式与数量提示靠近扫码输入区。

<a name="design-ux"></a>

## DESIGN.md + UX.md

State whether scanning may add a row and where quantity goes. · 说明扫描能否新增行以及数量去向。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#scan` · Barcode picking · 扫码拣货

**Try it · 试一试**　Type BX-70. Compare manual and planned modes before processing the scan. Undo the new line. · 输入 BX-70，对比手动与计划模式，处理后撤销新增行。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Put the scan mode beside the barcode field and return focus there after processing. An unplanned code must state whether it creates a line before counting units.

扫码框旁标明模式，计划外条码先说明是否新增，处理后回扫码框。

- **Stock · 可用库存**　Explain why availability is missing. · 说明库存入口缺失原因。

- **Scan · 扫码**　Preview the row policy before scanning. · 扫码前展示新增行规则。

- **Tracking · 追溯**　Name the required identifiers. · 写清需要的追溯标识。

## See also · 参见

[Transfer validation · 调拨预留与确认](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick) · [Transfer completion · 调拨完结](https://github.com/Billy775326/frontend-md/wiki/Enterprise-stock) · [Outbound picking · 出库拣货分配](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[ERPNext · fc7d31b2](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3) · [File change · 文件变更 2026-12-01](https://github.com/frappe/erpnext/commit/464970979b49303584be991e1939fd49aa38c3d0) · [Reference · 项目参考](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scan/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scan/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scan/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scan/demo.js)
