[Gallery · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [Index · 查找案例](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

[ERP](https://github.com/Billy775326/frontend-md/wiki/Gallery-workflow-ERP) / Payables clerk · 应付会计

# ERP / Purchase invoice sources · 采购发票取数

> Which source supplies the invoice lines? · 应付会计如何确定取数来源和日期口径？

**Role · 岗位**　Payables clerk · 应付会计　　**Design language · 设计语言**　Document picker · 单据取数表单

**Same action · 同一步操作**　Choose receipt as the source · 切换到采购收货

<a name="pair"></a>

<a name="pair-erp"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png" width="49%" align="top" alt="Purchase invoice sources · 采购发票取数 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png" width="49%" align="top" alt="Purchase invoice sources · 采购发票取数 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png" width="100%" align="top" alt="Purchase invoice sources · 采购发票取数 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png" width="100%" align="top" alt="Purchase invoice sources · 采购发票取数 · DESIGN.md + UX.md"></picture>

[↑ Back · 回到缩略图](#user-content-pair-erp)

</details>

**DESIGN.md**　Keep the supplier and company above the item table. Compare order and receipt filters before inspecting a line. · 先确定供应商与公司，再在物料表上方选择取数来源。两条路径共用物料列，切换时只强调筛选条件的差异。

**DESIGN.md + UX.md**　Show the applicable date and exclude returns beside the picker. · 在取数时标明日期口径及退货限制。

**Try it · 试一试**　Choose a receipt date, switch back to orders and verify that each date stays with its source. Add the selected lines and undo. · 选择收货日期再切回订单，核对两种日期各自保留。加入所选行后撤销。

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#erp` · Purchase invoice sources · 采购发票取数

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/demo.js)

## Reference project · 参考项目

[ERPNext · fc7d31b2](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3) · [File change · 文件变更 2026-12-05](https://github.com/frappe/erpnext/commit/32171d72e3f02ef71dff71ede4e84b249d35a902) · [Reference · 项目参考](https://docs.frappe.io/erpnext/purchase-invoice)

**More in ERP · 同类案例**　[Request for quotation · 询价转采购订单](https://github.com/Billy775326/frontend-md/wiki/Enterprise-buy)
