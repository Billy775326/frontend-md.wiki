[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　Odoo · Request for quotation · 询价转采购订单](https://github.com/Billy775326/frontend-md/wiki/Enterprise-buy)

# ERP / ERPNext · Purchase invoice sources · 采购发票取数

> Which source supplies the invoice lines?　应付会计如何确定取数来源和日期口径？

[frappe/erpnext · fc7d31b2](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3) · [File change · 文件变更 2026-12-05](https://github.com/frappe/erpnext/commit/32171d72e3f02ef71dff71ede4e84b249d35a902) · [Project reference · 项目参考](https://docs.frappe.io/erpnext/purchase-invoice)

**Reading order · 阅读顺序**　Keep the supplier and company above the item table. Compare order and receipt filters before inspecting a line.　先确定供应商与公司，再在物料表上方选择取数来源。两条路径共用物料列，切换时只强调筛选条件的差异。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png" width="49%" align="top" alt="ERPNext · Purchase invoice sources · 采购发票取数 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png" width="49%" align="top" alt="ERPNext · Purchase invoice sources · 采购发票取数 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png" width="100%" align="top" alt="ERPNext · Purchase invoice sources · 采购发票取数 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png" width="100%" align="top" alt="ERPNext · Purchase invoice sources · 采购发票取数 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Invoice header　发票抬头

The posting date and supplier bill date are separate fields.　过账日与供应商发票日期是两个字段。

[purchase_invoice.json · L230–650](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/accounts/doctype/purchase_invoice/purchase_invoice.json#L230-L650)　`supplier` `company` `posting_date` `bill_no` `bill_date` `items`

### Purchase order　采购订单

The picker filters submitted orders by company and billing progress and excludes closed or held orders.　订单入口按公司和开票进度过滤已提交订单，排除关闭和暂停状态。

[purchase_invoice.js · L169–193](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/accounts/doctype/purchase_invoice/purchase_invoice.js#L169-L193)　`schedule_date` `per_billed` `supplier` `company`

### Purchase receipt　采购收货

The receipt picker uses posting date and excludes returns and certain terminal states.　收货入口按过账日期查询，排除退货及部分终态单据。

[purchase_invoice.js · L195–218](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/accounts/doctype/purchase_invoice/purchase_invoice.js#L195-L218)　`posting_date` `is_return` `qty` `amount` `billed_amt`

## UX proposals · 体验建议

**Invoice header　发票抬头**　Keep both date labels visible when space is tight.　窄屏也保留两种日期的完整标签，防止录反。

**Purchase order　采购订单**　Explain the billing filter beside an empty list before suggesting a new invoice.　列表为空时先列出开票进度和状态限制，允许返回调整交货日期。

**Purchase receipt　采购收货**　Clear the schedule filter on switching and name the date in the new filter.　切换时清掉订单交货日期条件，明确显示收货过账日，保留公司上下文。

**Verify in source · 源码复核**　Verify the date key for each picker and identify the return exclusion.　核对两个入口的日期键，并指出收货入口的退货排除条件。

**Scope · 边界**　The picker alone cannot establish three-way matching or posting authority.　取数条件无法证明系统已完成三单匹配或允许过账。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　Odoo · Request for quotation · 询价转采购订单](https://github.com/Billy775326/frontend-md/wiki/Enterprise-buy)
