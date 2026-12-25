**Purchase invoice sources · 采购发票取数**

Which source supplies the invoice lines? · 应付会计如何确定取数来源和日期口径？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Enterprise Resource Planning (ERP) · 企业资源计划

**Role · 岗位**　Payables clerk · 应付会计　　**Design language · 设计语言**　Document picker · 单据取数表单

<a name="pair"></a>

**Same action · 同一步操作**　Choose receipt as the source · 切换到采购收货

<a name="pair-erp"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-en.png" width="49%" align="top" alt="Purchase invoice sources · 采购发票取数 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux-en.png" width="49%" align="top" alt="Purchase invoice sources · 采购发票取数 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-en.png" width="100%" align="top" alt="Purchase invoice sources · 采购发票取数 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux-en.png" width="100%" align="top" alt="Purchase invoice sources · 采购发票取数 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-erp)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Keep the supplier and company above the item table. Compare order and receipt filters before inspecting a line. · 先确定供应商与公司，再在物料表上方选择取数来源。两条路径共用物料列，切换时只强调筛选条件的差异。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Show the applicable date and exclude returns beside the picker. · 在取数时标明日期口径及退货限制。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#erp` · Purchase invoice sources · 采购发票取数

**Try it · 试一试**　Choose a receipt date, switch back to orders and verify that each date stays with its source. Add the selected lines and undo. · 选择收货日期再切回订单，核对两种日期各自保留。加入所选行后撤销。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Place the date label in the source picker, keeping order delivery and receipt posting dates separate. Switch sources with the same date in both fields and ask which date filters the lines. Matching and posting require separate checks.

取数面板区分订单交货日与收货过账日。用同一天切换来源，核对日期含义。匹配与过账另验。

- **Invoice header · 发票抬头**　Keep both date labels visible when space is tight. · 窄屏也保留两种日期的完整标签，防止录反。

- **Purchase order · 采购订单**　Explain the billing filter beside an empty list before suggesting a new invoice. · 列表为空时先列出开票进度和状态限制，允许返回调整交货日期。

- **Purchase receipt · 采购收货**　Clear the schedule filter on switching and name the date in the new filter. · 切换时清掉订单交货日期条件，明确显示收货过账日，保留公司上下文。

## See also · 参见

[Request for quotation · 询价转采购订单](https://github.com/Billy775326/frontend-md/wiki/Enterprise-buy)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[ERPNext · fc7d31b2](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3) · [File change · 文件变更 2026-12-05](https://github.com/frappe/erpnext/commit/32171d72e3f02ef71dff71ede4e84b249d35a902) · [Reference · 项目参考](https://docs.frappe.io/erpnext/purchase-invoice)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/demo.js)
