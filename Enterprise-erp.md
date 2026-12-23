[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Operations · 业务后台

# ERP · Invoice matching · 采购三单匹配

> 核对这张发票，找出需要补证的项目并告知相应岗位。现在账上发生了什么？

<a name="pair"></a>

**Same step · 截图节点**　Exceptions only · INV-408

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png" width="49%" align="top" alt="ERP · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png" width="49%" align="top" alt="ERP · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png" width="100%" align="top" alt="ERP · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png" width="100%" align="top" alt="ERP · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

Unmatched units and their value stay beside line 02. 同一差异行显示 4 件和 96 美元。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **ERP**

Exceptions only → Check receipt GR-513 → Back to match → Check receipt GR-513 → Send query to Receiving

RQ-18 references line 02. USD 96 remains on hold. Reject the design if someone reads USD 1,392 as the disputed amount.

## Decision · 设计取舍

Do not bury each source in its own detail drawer. At the exception, show 20 billed minus 16 received, then four units at USD 24. Keep the filter when checking GR-513.

缩小到异常行后，直接解释数量与金额的关系。收货岗可以补凭证，应付岗只能发起核查。送查后保留挂起状态，不能出现“已入账”反馈。

## Sources and scope · 来源与边界

[Microsoft Dynamics 365 · Three-way matching](https://learn.microsoft.com/en-us/dynamics365/finance/accounts-payable/accounts-payable-invoice-matching)

The matching model compares ordered price and invoice price, plus received and invoiced quantities. This fixture fixes prices and isolates one quantity mismatch.

审批阈值与三单匹配容差由财务管理员配置。生产环境重新核对凭证版本、单位与币种。已有并发收货时重新匹配，不能沿用旧差额。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
