**Enterprise Applications & Administration · 企业应用与管理后台**

These examples cover decisions made by employees, operators and administrators, from submitting a request to reviewing access.

本类收录员工自助、业务处理、现场作业和系统管理等场景，涵盖从发起申请到复核权限的不同决策。

<a name="examples"></a>

## Contents · 目录

- [Administration · 系统管理](#user-content-administration) (3)
- [Operations · 业务后台](#user-content-operations) (17)
- [Field · 现场作业](#user-content-field) (6)
- [Service · 服务与协作](#user-content-service) (3)

<details>
<summary>Workflows · 案例列表（29）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Keycloak](https://github.com/Billy775326/frontend-md/wiki/Enterprise-admin) | Role mappings · 直接与继承角色 |
| [Grafana](https://github.com/Billy775326/frontend-md/wiki/Enterprise-org) | Organization members · 组织成员角色 |
| [芋道 Yudao](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scope) | Department access · 角色部门数据范围 |
| [芋道 Yudao](https://github.com/Billy775326/frontend-md/wiki/Enterprise-apply) | Leave workflow · 请假发起与修订 |
| [Apache Superset](https://github.com/Billy775326/frontend-md/wiki/Enterprise-bi) | Drill to detail · 图表明细下钻 |
| [Odoo](https://github.com/Billy775326/frontend-md/wiki/Enterprise-buy) | Request for quotation · 询价转采购订单 |
| [Odoo](https://github.com/Billy775326/frontend-md/wiki/Enterprise-crm) | Merge opportunities · 商机合并向导 |
| [OrangeHRM](https://github.com/Billy775326/frontend-md/wiki/Enterprise-days) | Bulk leave review · 批量休假审批 |
| [ERPNext](https://github.com/Billy775326/frontend-md/wiki/Enterprise-erp) | Purchase invoice sources · 采购发票取数 |
| [Frappe HR](https://github.com/Billy775326/frontend-md/wiki/Enterprise-hrm) | Leave application · 移动端请假 |
| [InvenTree](https://github.com/Billy775326/frontend-md/wiki/Enterprise-inv) | Compare bills of materials · 装配物料清单对比 |
| [Odoo](https://github.com/Billy775326/frontend-md/wiki/Enterprise-leave) | Time off review · 休假审批卡片 |
| [Metabase](https://github.com/Billy775326/frontend-md/wiki/Enterprise-met) | Question alerts · 查询提醒 |
| [芋道 Yudao](https://github.com/Billy775326/frontend-md/wiki/Enterprise-oa) | Task decisions · 审批退回与拒绝 |
| [DocDokuPLM](https://github.com/Billy775326/frontend-md/wiki/Enterprise-plm) | BOM check-in · 物料清单级联签入 |
| [ERPNext](https://github.com/Billy775326/frontend-md/wiki/Enterprise-qms) | Inspection criteria · 质检判定规则 |
| [ERPNext](https://github.com/Billy775326/frontend-md/wiki/Enterprise-quality) | Quality action · 纠正与预防措施 |
| [Frappe CRM](https://github.com/Billy775326/frontend-md/wiki/Enterprise-sales) | Lead sync failures · 线索同步失败 |
| [frePPLe](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scm) | Purchase order status · 采购计划与入库 |
| [Odoo](https://github.com/Billy775326/frontend-md/wiki/Enterprise-supply) | Replenishment rules · 补货规则 |
| [Odoo](https://github.com/Billy775326/frontend-md/wiki/Enterprise-make) | Manufacturing order · 制造单排程与生产 |
| [KTG MES](https://github.com/Billy775326/frontend-md/wiki/Enterprise-mes) | Production feedback · 生产报工审核 |
| [Odoo](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick) | Transfer validation · 调拨预留与确认 |
| [ERPNext](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scan) | Barcode picking · 扫码拣货 |
| [InvenTree](https://github.com/Billy775326/frontend-md/wiki/Enterprise-stock) | Transfer completion · 调拨完结 |
| [OpenBoxes](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms) | Outbound picking · 出库拣货分配 |
| [Redmine](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pm) | Issue assignment · 问题状态与分派 |
| [GLPI](https://github.com/Billy775326/frontend-md/wiki/Enterprise-serv) | Ticket priority · 服务工单优先级 |
| [Frappe Helpdesk](https://github.com/Billy775326/frontend-md/wiki/Enterprise-ticket) | Bulk replies · 批量回复工单 |

</details>

The images show the same action with fictional data. 两版截图采用相同的模拟数据，展示同一步操作。

<a name="administration"></a>

## Administration · 系统管理

<a name="example-admin"></a>

### Role mappings · 直接与继承角色

**Category · 类别**　System Administration · 系统管理

**Access administrator · 权限管理员**　·　Reveal inherited roles · 显示继承角色

<a name="pair-admin"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-en.png" width="49%" align="top" alt="Role mappings · 直接与继承角色 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux-en.png" width="49%" align="top" alt="Role mappings · 直接与继承角色 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-en.png" width="100%" align="top" alt="Role mappings · 直接与继承角色 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux-en.png" width="100%" align="top" alt="Role mappings · 直接与继承角色 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-admin)

</details>

Explain non-selectable rows and the scope of removal. · 解释继承行禁选与撤权范围。

[Keycloak · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-admin) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-org"></a>

### Organization members · 组织成员角色

**Category · 类别**　System Administration · 系统管理

**Organization admin · 组织管理员**　·　Inspect identity sync · 查看身份源同步

<a name="pair-org"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-en.png" width="49%" align="top" alt="Organization members · 组织成员角色 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux-en.png" width="49%" align="top" alt="Organization members · 组织成员角色 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-en.png" width="100%" align="top" alt="Organization members · 组织成员角色 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux-en.png" width="100%" align="top" alt="Organization members · 组织成员角色 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-org)

</details>

Keep the lock reason visible without hovering. · 直接展示锁定原因，无需悬停。

[Grafana · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-org) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/org/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-scope"></a>

### Department access · 角色部门数据范围

**Category · 类别**　System Administration · 系统管理

**Access administrator · 权限管理员**　·　Select custom departments · 选择自定义部门

<a name="pair-scope"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-en.png" width="49%" align="top" alt="Department access · 角色部门数据范围 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux-en.png" width="49%" align="top" alt="Department access · 角色部门数据范围 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-en.png" width="100%" align="top" alt="Department access · 角色部门数据范围 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux-en.png" width="100%" align="top" alt="Department access · 角色部门数据范围 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-scope)

</details>

Separate expansion from selection and explain the submitted scope. · 区分展开与选择，说明实际提交范围。

[芋道 Yudao · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scope) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="operations"></a>

## Operations · 业务后台

<a name="example-apply"></a>

### Leave workflow · 请假发起与修订

**Category · 类别**　Office Automation (OA) · 办公自动化

**Employee · 员工**　·　Switch to revision · 切换到修订

<a name="pair-apply"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-en.png" width="49%" align="top" alt="Leave workflow · 请假发起与修订 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux-en.png" width="49%" align="top" alt="Leave workflow · 请假发起与修订 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-en.png" width="100%" align="top" alt="Leave workflow · 请假发起与修订 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux-en.png" width="100%" align="top" alt="Leave workflow · 请假发起与修订 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-apply)

</details>

Retain the draft and show exactly which fields changed. · 保留输入并标出实际变动字段。

[芋道 Yudao · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-apply) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-bi"></a>

### Drill to detail · 图表明细下钻

**Category · 类别**　Business Intelligence (BI) · 商业智能

**Analyst · 分析师**　·　Change page size · 切换每页条数

<a name="pair-bi"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-en.png" width="49%" align="top" alt="Drill to detail · 图表明细下钻 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux-en.png" width="49%" align="top" alt="Drill to detail · 图表明细下钻 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-en.png" width="100%" align="top" alt="Drill to detail · 图表明细下钻 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux-en.png" width="100%" align="top" alt="Drill to detail · 图表明细下钻 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-bi)

</details>

Retain the filter and announce the page reset. · 保留过滤条件，提示返回第一页。

[Apache Superset · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-bi) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-buy"></a>

### Request for quotation · 询价转采购订单

**Category · 类别**　Enterprise Resource Planning (ERP) · 企业资源计划

**Buyer · 采购员**　·　Open approval review · 查看待批准动作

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

Name the handoff and isolate the approval step. · 明确交接对象，单独放置批准动作。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-buy) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-crm"></a>

### Merge opportunities · 商机合并向导

**Category · 类别**　Customer Relationship Management (CRM) · 客户关系管理

**Sales manager · 销售主管**　·　Review reassignment · 复核归属

<a name="pair-crm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-en.png" width="49%" align="top" alt="Merge opportunities · 商机合并向导 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux-en.png" width="49%" align="top" alt="Merge opportunities · 商机合并向导 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-en.png" width="100%" align="top" alt="Merge opportunities · 商机合并向导 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux-en.png" width="100%" align="top" alt="Merge opportunities · 商机合并向导 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-crm)

</details>

Check team membership before accepting an owner change. · 改负责人时优先检查团队归属。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-crm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-days"></a>

### Bulk leave review · 批量休假审批

**Category · 类别**　Human Resource Management (HRM) · 人力资源管理

**Supervisor · 主管**　·　Select Ivy alongside Noah · 保留 Noah 并勾选 Ivy

<a name="pair-days"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-en.png" width="49%" align="top" alt="Bulk leave review · 批量休假审批 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-ux-en.png" width="49%" align="top" alt="Bulk leave review · 批量休假审批 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-en.png" width="100%" align="top" alt="Bulk leave review · 批量休假审批 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-ux-en.png" width="100%" align="top" alt="Bulk leave review · 批量休假审批 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-days)

</details>

Show only common decisions and explain the missing ones. · 只保留共同动作并解释缺失项。

[OrangeHRM · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-days) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/days/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-erp"></a>

### Purchase invoice sources · 采购发票取数

**Category · 类别**　Enterprise Resource Planning (ERP) · 企业资源计划

**Payables clerk · 应付会计**　·　Choose receipt as the source · 切换到采购收货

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

Show the applicable date and exclude returns beside the picker. · 在取数时标明日期口径及退货限制。

[ERPNext · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-erp) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-hrm"></a>

### Leave application · 移动端请假

**Category · 类别**　Human Resource Management (HRM) · 人力资源管理

**Employee · 员工**　·　Request a half day · 选择半天假

<a name="pair-hrm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-en.png" width="49%" align="top" alt="Leave application · 移动端请假 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux-en.png" width="49%" align="top" alt="Leave application · 移动端请假 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-en.png" width="100%" align="top" alt="Leave application · 移动端请假 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux-en.png" width="100%" align="top" alt="Leave application · 移动端请假 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-hrm)

</details>

Constrain the half-day picker to the chosen interval. · 根据起止日期约束半天日期。

[Frappe HR · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-hrm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-inv"></a>

### Compare bills of materials · 装配物料清单对比

**Category · 类别**　Product Lifecycle Management (PLM) · 产品生命周期管理

**Design engineer · 设计工程师**　·　Filter differences · 仅查看差异

<a name="pair-inv"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-en.png" width="49%" align="top" alt="Compare bills of materials · 装配物料清单对比 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux-en.png" width="49%" align="top" alt="Compare bills of materials · 装配物料清单对比 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-en.png" width="100%" align="top" alt="Compare bills of materials · 装配物料清单对比 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux-en.png" width="100%" align="top" alt="Compare bills of materials · 装配物料清单对比 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-inv)

</details>

Preserve references in both columns while comparing quantities. · 比较数量时保留两侧位号。

[InvenTree · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-inv) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/inv/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-leave"></a>

### Time off review · 休假审批卡片

**Category · 类别**　Human Resource Management (HRM) · 人力资源管理

**Supervisor · 主管**　·　Switch to validation · 切换到核准阶段

<a name="pair-leave"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-en.png" width="49%" align="top" alt="Time off review · 休假审批卡片 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-ux-en.png" width="49%" align="top" alt="Time off review · 休假审批卡片 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-en.png" width="100%" align="top" alt="Time off review · 休假审批卡片 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-ux-en.png" width="100%" align="top" alt="Time off review · 休假审批卡片 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-leave)

</details>

Pair the review stage with its permitted decision. · 把审核阶段与可用决策放在一起。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-leave) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/leave/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-met"></a>

### Question alerts · 查询提醒

**Category · 类别**　Business Intelligence (BI) · 商业智能

**Analyst · 分析师**　·　Select below goal · 选择低于目标

<a name="pair-met"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-en.png" width="49%" align="top" alt="Question alerts · 查询提醒 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux-en.png" width="49%" align="top" alt="Question alerts · 查询提醒 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-en.png" width="100%" align="top" alt="Question alerts · 查询提醒 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux-en.png" width="100%" align="top" alt="Question alerts · 查询提醒 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-met)

</details>

Restate trigger direction and frequency together. · 在保存前一并复核方向与检查频率。

[Metabase · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-met) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/met/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-oa"></a>

### Task decisions · 审批退回与拒绝

**Category · 类别**　Office Automation (OA) · 办公自动化

**Approver · 审批人**　·　Choose return · 选择退回

<a name="pair-oa"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-en.png" width="49%" align="top" alt="Task decisions · 审批退回与拒绝 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux-en.png" width="49%" align="top" alt="Task decisions · 审批退回与拒绝 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-en.png" width="100%" align="top" alt="Task decisions · 审批退回与拒绝 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux-en.png" width="100%" align="top" alt="Task decisions · 审批退回与拒绝 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-oa)

</details>

Expose the target and separate rejection from revision. · 展示退回目标并分开拒绝与修订。

[芋道 Yudao · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-oa) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-plm"></a>

### BOM check-in · 物料清单级联签入

**Category · 类别**　Product Lifecycle Management (PLM) · 产品生命周期管理

**Design engineer · 设计工程师**　·　Open cascade check-in · 打开级联签入

<a name="pair-plm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-en.png" width="49%" align="top" alt="BOM check-in · 物料清单级联签入 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux-en.png" width="49%" align="top" alt="BOM check-in · 物料清单级联签入 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-en.png" width="100%" align="top" alt="BOM check-in · 物料清单级联签入 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux-en.png" width="100%" align="top" alt="BOM check-in · 物料清单级联签入 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-plm)

</details>

Separate cancelling the action from skipping the note. · 区分取消签入与跳过说明。

[DocDokuPLM · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-plm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-qms"></a>

### Inspection criteria · 质检判定规则

**Category · 类别**　Quality Management Systems (QMS) · 质量管理系统

**Inspector · 质检员**　·　Check missing readings · 检查缺失读数

<a name="pair-qms"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-en.png" width="49%" align="top" alt="Inspection criteria · 质检判定规则 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux-en.png" width="49%" align="top" alt="Inspection criteria · 质检判定规则 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-en.png" width="100%" align="top" alt="Inspection criteria · 质检判定规则 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux-en.png" width="100%" align="top" alt="Inspection criteria · 质检判定规则 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-qms)

</details>

Identify blank inputs before evaluating the inclusive limits. · 判定上下界前先定位缺失值。

[ERPNext · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-qms) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-quality"></a>

### Quality action · 纠正与预防措施

**Category · 类别**　Quality Management Systems (QMS) · 质量管理系统

**Quality engineer · 质量工程师**　·　Select prevention · 选择预防措施

<a name="pair-quality"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-en.png" width="49%" align="top" alt="Quality action · 纠正与预防措施 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux-en.png" width="49%" align="top" alt="Quality action · 纠正与预防措施 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-en.png" width="100%" align="top" alt="Quality action · 纠正与预防措施 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux-en.png" width="100%" align="top" alt="Quality action · 纠正与预防措施 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-quality)

</details>

Separate the action type from the read-only status. · 分开措施类型与只读状态。

[ERPNext · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-quality) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/quality/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-sales"></a>

### Lead sync failures · 线索同步失败

**Category · 类别**　Customer Relationship Management (CRM) · 客户关系管理

**Sales operations · 销售运营**　·　Inspect the retry condition · 检查重试条件

<a name="pair-sales"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-en.png" width="49%" align="top" alt="Lead sync failures · 线索同步失败 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux-en.png" width="49%" align="top" alt="Lead sync failures · 线索同步失败 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-en.png" width="100%" align="top" alt="Lead sync failures · 线索同步失败 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux-en.png" width="100%" align="top" alt="Lead sync failures · 线索同步失败 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-sales)

</details>

Separate the failure reason from technical details and gate retries. · 分离原因和技术详情，限制重复重试。

[Frappe CRM · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-sales) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-scm"></a>

### Purchase order status · 采购计划与入库

**Category · 类别**　Supply Chain Management (SCM) · 供应链管理

**Buyer · 采购员**　·　Select completed · 选择已执行

<a name="pair-scm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-en.png" width="49%" align="top" alt="Purchase order status · 采购计划与入库 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux-en.png" width="49%" align="top" alt="Purchase order status · 采购计划与入库 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-en.png" width="100%" align="top" alt="Purchase order status · 采购计划与入库 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux-en.png" width="100%" align="top" alt="Purchase order status · 采购计划与入库 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-scm)

</details>

Distinguish execution from stock receipt on the timeline. · 在时间线上区分已执行与库存已增加。

[frePPLe · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-supply"></a>

### Replenishment rules · 补货规则

**Category · 类别**　Supply Chain Management (SCM) · 供应链管理

**Replenishment planner · 补货计划员**　·　Enable automatic ordering · 开启自动补货

<a name="pair-supply"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-en.png" width="49%" align="top" alt="Replenishment rules · 补货规则 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux-en.png" width="49%" align="top" alt="Replenishment rules · 补货规则 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-en.png" width="100%" align="top" alt="Replenishment rules · 补货规则 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux-en.png" width="100%" align="top" alt="Replenishment rules · 补货规则 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-supply)

</details>

Explain the quantity lock and preserve manual input. · 说明数量锁定原因并保留手动值。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-supply) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="field"></a>

## Field · 现场作业

<a name="example-make"></a>

### Manufacturing order · 制造单排程与生产

**Category · 类别**　Manufacturing Execution Systems (MES) · 制造执行系统

**Production planner · 生产计划员**　·　Review production without components · 核对无组件生产

<a name="pair-make"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-en.png" width="49%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux-en.png" width="49%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-en.png" width="100%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux-en.png" width="100%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-make)

</details>

Provide a direct return to materials before continuing. · 继续之前可以直接回到组件核对。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-make) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mes"></a>

### Production feedback · 生产报工审核

**Category · 类别**　Manufacturing Execution Systems (MES) · 制造执行系统

**Shop operator · 报工员**　·　Open quantity review · 核对报工数量

<a name="pair-mes"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-en.png" width="49%" align="top" alt="Production feedback · 生产报工审核 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux-en.png" width="49%" align="top" alt="Production feedback · 生产报工审核 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-en.png" width="100%" align="top" alt="Production feedback · 生产报工审核 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux-en.png" width="100%" align="top" alt="Production feedback · 生产报工审核 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-mes)

</details>

Keep the sum beside both counts and locate missing inputs. · 在两项旁显示合计，定位未填数量。

[KTG MES · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-mes) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-pick"></a>

### Transfer validation · 调拨预留与确认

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

### Barcode picking · 扫码拣货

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

### Transfer completion · 调拨完结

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

### Outbound picking · 出库拣货分配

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

<a name="service"></a>

## Service · 服务与协作

<a name="example-pm"></a>

### Issue assignment · 问题状态与分派

**Category · 类别**　Project Management (PM) · 项目管理

**Project lead · 项目负责人**　·　Inspect self-assignment · 查看指派给我

<a name="pair-pm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-en.png" width="49%" align="top" alt="Issue assignment · 问题状态与分派 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux-en.png" width="49%" align="top" alt="Issue assignment · 问题状态与分派 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-en.png" width="100%" align="top" alt="Issue assignment · 问题状态与分派 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux-en.png" width="100%" align="top" alt="Issue assignment · 问题状态与分派 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-pm)

</details>

Show eligibility beside the owner and retain priority. · 显示可分派条件并保留优先级。

[Redmine · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-serv"></a>

### Ticket priority · 服务工单优先级

**Category · 类别**　IT Service Management (ITSM) · IT 服务管理

**Service agent · 服务台专员**　·　Change impact · 调整影响范围

<a name="pair-serv"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-en.png" width="49%" align="top" alt="Ticket priority · 服务工单优先级 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux-en.png" width="49%" align="top" alt="Ticket priority · 服务工单优先级 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-en.png" width="100%" align="top" alt="Ticket priority · 服务工单优先级 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux-en.png" width="100%" align="top" alt="Ticket priority · 服务工单优先级 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-serv)

</details>

Show the example matrix used to calculate priority. · 显示演示优先级矩阵，方便核对联动结果。

[GLPI · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-serv) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-ticket"></a>

### Bulk replies · 批量回复工单

**Category · 类别**　Customer Support · 客户支持

**Service agent · 服务台专员**　·　Review reply scope · 核对回复范围

<a name="pair-ticket"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-en.png" width="49%" align="top" alt="Bulk replies · 批量回复工单 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-ux-en.png" width="49%" align="top" alt="Bulk replies · 批量回复工单 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-en.png" width="100%" align="top" alt="Bulk replies · 批量回复工单 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-ux-en.png" width="100%" align="top" alt="Bulk replies · 批量回复工单 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-ticket)

</details>

Review the selection before reusing a draft. · 复用草稿前先核对接收范围。

[Frappe Helpdesk · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-ticket) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/ticket/UX.md) · [↑ Index · 目录](#user-content-examples)

## See also · 参见

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)
