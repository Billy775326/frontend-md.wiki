[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　ERPNext · Purchase invoice sources · 采购发票取数](https://github.com/Billy775326/frontend-md/wiki/Enterprise-erp)

# ERP / Odoo · Request for quotation · 询价转采购订单

> When does the buyer need a separate approval action?　采购员什么时候需要单独的批准动作？

[odoo/odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-11-24](https://github.com/odoo/odoo/commit/8e2236764da419a98abba018b60707fce7427f84) · [Project reference · 项目参考](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db)

**Reading order · 阅读顺序**　Read the order header before comparing fulfillment columns.　先看订单头动作，再比较收货与开票列。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design.png" width="49%" align="top" alt="Odoo · Request for quotation · 询价转采购订单 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux.png" width="49%" align="top" alt="Odoo · Request for quotation · 询价转采购订单 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design.png" width="100%" align="top" alt="Odoo · Request for quotation · 询价转采购订单 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux.png" width="100%" align="top" alt="Odoo · Request for quotation · 询价转采购订单 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Quotation　发送与确认

Draft and sent states both expose confirmation.　草稿与已发送状态均有确认入口。

[purchase_views.xml · L115–122](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/purchase/views/purchase_views.xml#L115-L122)　`action_rfq_send` `button_confirm` `draft` `sent`

### Approval　批准入口

Approval has state and group restrictions.　批准入口受状态和用户组约束。

[purchase_views.xml · L116–119](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/purchase/views/purchase_views.xml#L116-L119)　`button_approve` `groups`

### Fulfillment　履约列

Billed quantity affects unit price editing.　已开票数量影响单价可编辑性。

[purchase_views.xml · L299–311](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/purchase/views/purchase_views.xml#L299-L311)　`qty_received` `qty_invoiced` `price_unit`

## UX proposals · 体验建议

**Quotation　发送与确认**　Name the document type in the send action.　发送时写明发的是询价单还是采购单。

**Approval　批准入口**　Explain the approval handoff when confirmation is pending.　进入待批准后提示下一步由谁处理。

**Fulfillment　履约列**　Explain the price lock beside billed quantity.　单价锁定时关联提示已开票数量。

**Verify in source · 源码复核**　Trace confirmation and approval to separate buttons.　指出确认和批准各自的显示条件。

**Scope · 边界**　View declarations do not specify local approval limits.　视图无法确定企业实际审批额度。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　ERPNext · Purchase invoice sources · 采购发票取数](https://github.com/Billy775326/frontend-md/wiki/Enterprise-erp)
