**Request for quotation · 询价转采购订单**

When does the buyer need a separate approval action? · 采购员什么时候需要单独的批准动作？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Enterprise Resource Planning (ERP) · 企业资源计划

**Role · 岗位**　Buyer · 采购员　　**Design language · 设计语言**　Order header · 单据状态栏

<a name="pair"></a>

**Same action · 同一步操作**　Open approval review · 查看待批准动作

<a name="pair-buy"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-en.png" width="49%" align="top" alt="Request for quotation · 询价转采购订单 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux-en.png" width="49%" align="top" alt="Request for quotation · 询价转采购订单 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-en.png" width="100%" align="top" alt="Request for quotation · 询价转采购订单 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux-en.png" width="100%" align="top" alt="Request for quotation · 询价转采购订单 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-buy)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Read the order header before comparing fulfillment columns. · 先看订单头动作，再比较收货与开票列。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Name the handoff and isolate the approval step. · 明确交接对象，单独放置批准动作。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#buy` · Request for quotation · 询价转采购订单

**Try it · 试一试**　Follow PO-708 into approval, check the handoff and approve. Undo to return to the decision. · 进入 PO-708 的待批准阶段，核对交接后批准。撤销后回到原决策点。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Give the purchasing approver a distinct decision after the quotation handoff. A pending order can identify its next owner without implying approval.

询价交接后标明下一处理人，批准独立于转单。

- **Quotation · 发送与确认**　Name the document type in the send action. · 发送时写明发的是询价单还是采购单。

- **Approval · 批准入口**　Explain the approval handoff when confirmation is pending. · 进入待批准后提示下一步由谁处理。

- **Fulfillment · 履约列**　Explain the price lock beside billed quantity. · 单价锁定时关联提示已开票数量。

## See also · 参见

[Purchase invoice sources · 采购发票取数](https://github.com/Billy775326/frontend-md/wiki/Enterprise-erp)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-11-24](https://github.com/odoo/odoo/commit/8e2236764da419a98abba018b60707fce7427f84) · [Reference · 项目参考](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/demo.js)
