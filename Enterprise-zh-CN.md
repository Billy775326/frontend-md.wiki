**企业应用与管理后台**

本类收录员工自助、业务处理、现场作业和系统管理等场景，涵盖从发起申请到复核权限的不同决策。

解压项目后打开 `enterprise/index.html`，切换到中文。两版使用相同的模拟数据，参考项目仅用于说明设计来源。

<a name="examples"></a>

## 目录

- [系统管理](#user-content-administration)（3）
- [业务后台](#user-content-operations)（17）
- [现场作业](#user-content-field)（6）
- [服务与协作](#user-content-service)（3）

<a name="administration"></a>

## 系统管理

| 岗位 | 任务 | 参考项目 |
| --- | --- | --- |
| 权限管理员 | [直接与继承角色](#user-content-example-admin) | Keycloak |
| 组织管理员 | [组织成员角色](#user-content-example-org) | Grafana |
| 权限管理员 | [角色部门数据范围](#user-content-example-scope) | 芋道 Yudao |

<a name="example-admin"></a>

### 直接与继承角色

**系统管理**　·　权限管理员　·　角色矩阵

管理员能在当前表格中直接移除继承角色吗？

**同一步操作**　显示继承角色

<a name="pair-admin"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design.png" width="49%" align="top" alt="直接与继承角色 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux.png" width="49%" align="top" alt="直接与继承角色 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design.png" width="100%" align="top" alt="直接与继承角色 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux.png" width="100%" align="top" alt="直接与继承角色 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-admin)

</details>

解释继承行禁选与撤权范围。

**试一试**　移除直接授权，继承行仍可见且不可选。撤销后应恢复两行。

[Keycloak · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-admin) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-org"></a>

### 组织成员角色

**系统管理**　·　组织管理员　·　可编辑表格

怎样判断角色是否受身份源管理？

**同一步操作**　查看身份源同步

<a name="pair-org"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design.png" width="49%" align="top" alt="组织成员角色 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux.png" width="49%" align="top" alt="组织成员角色 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design.png" width="100%" align="top" alt="组织成员角色 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux.png" width="100%" align="top" alt="组织成员角色 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-org)

</details>

直接展示锁定原因，无需悬停。

**试一试**　查看锁定原因，打开移除确认后取消。关闭同步后可改角色。

[Grafana · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-org) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/org/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-scope"></a>

### 角色部门数据范围

**系统管理**　·　权限管理员　·　范围树

切出自定义范围后，部门选择如何提交？

**同一步操作**　选择自定义部门

<a name="pair-scope"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design.png" width="49%" align="top" alt="角色部门数据范围 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux.png" width="49%" align="top" alt="角色部门数据范围 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design.png" width="100%" align="top" alt="角色部门数据范围 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux.png" width="100%" align="top" alt="角色部门数据范围 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-scope)

</details>

区分展开与选择，说明实际提交范围。

**试一试**　收起再展开，East 应保持选中。清空勾选后核对保存限制。

[芋道 Yudao · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scope) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/UX.md) · [↑ 目录](#user-content-examples)

<a name="operations"></a>

## 业务后台

| 岗位 | 任务 | 参考项目 |
| --- | --- | --- |
| 员工 | [请假发起与修订](#user-content-example-apply) | 芋道 Yudao |
| 分析师 | [图表明细下钻](#user-content-example-bi) | Apache Superset |
| 采购员 | [询价转采购订单](#user-content-example-buy) | Odoo |
| 销售主管 | [商机合并向导](#user-content-example-crm) | Odoo |
| 主管 | [批量休假审批](#user-content-example-days) | OrangeHRM |
| 应付会计 | [采购发票取数](#user-content-example-erp) | ERPNext |
| 员工 | [移动端请假](#user-content-example-hrm) | Frappe HR |
| 设计工程师 | [装配物料清单对比](#user-content-example-inv) | InvenTree |
| 主管 | [休假审批卡片](#user-content-example-leave) | Odoo |
| 分析师 | [查询提醒](#user-content-example-met) | Metabase |
| 审批人 | [审批退回与拒绝](#user-content-example-oa) | 芋道 Yudao |
| 设计工程师 | [物料清单级联签入](#user-content-example-plm) | DocDokuPLM |
| 质检员 | [质检判定规则](#user-content-example-qms) | ERPNext |
| 质量工程师 | [纠正与预防措施](#user-content-example-quality) | ERPNext |
| 销售运营 | [线索同步失败](#user-content-example-sales) | Frappe CRM |
| 采购员 | [采购计划与入库](#user-content-example-scm) | frePPLe |
| 补货计划员 | [补货规则](#user-content-example-supply) | Odoo |

<a name="example-apply"></a>

### 请假发起与修订

**办公自动化**　·　员工　·　修订表单

修改申请是否会重新发起流程？

**同一步操作**　切换到修订

<a name="pair-apply"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design.png" width="49%" align="top" alt="请假发起与修订 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux.png" width="49%" align="top" alt="请假发起与修订 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design.png" width="100%" align="top" alt="请假发起与修订 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux.png" width="100%" align="top" alt="请假发起与修订 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-apply)

</details>

保留输入并标出实际变动字段。

**试一试**　将结束日改回 7 月 10 日清除差异，再改为 11 日并保存修订。

[芋道 Yudao · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-apply) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-bi"></a>

### 图表明细下钻

**商业智能**　·　分析师　·　下钻表格

分析师调整明细页大小后哪些状态会改变？

**同一步操作**　切换每页条数

<a name="pair-bi"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png" width="49%" align="top" alt="图表明细下钻 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png" width="49%" align="top" alt="图表明细下钻 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png" width="100%" align="top" alt="图表明细下钻 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png" width="100%" align="top" alt="图表明细下钻 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-bi)

</details>

保留过滤条件，提示返回第一页。

**试一试**　从第二页切到每页四条，再筛选 East，核对四条记录合计 130 美元。

[Apache Superset · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-bi) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-buy"></a>

### 询价转采购订单

**企业资源计划**　·　采购员　·　单据状态栏

采购员什么时候需要单独的批准动作？

**同一步操作**　查看待批准动作

<a name="pair-buy"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design.png" width="49%" align="top" alt="询价转采购订单 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux.png" width="49%" align="top" alt="询价转采购订单 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design.png" width="100%" align="top" alt="询价转采购订单 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/buy/design-ux.png" width="100%" align="top" alt="询价转采购订单 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-buy)

</details>

明确交接对象，单独放置批准动作。

**试一试**　进入 PO-708 的待批准阶段，核对交接后批准。撤销后回到原决策点。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-buy) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/buy/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-crm"></a>

### 商机合并向导

**客户关系管理**　·　销售主管　·　合并向导

合并不同销售人员的商机时，归属如何决定？

**同一步操作**　复核归属

<a name="pair-crm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design.png" width="49%" align="top" alt="商机合并向导 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux.png" width="49%" align="top" alt="商机合并向导 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design.png" width="100%" align="top" alt="商机合并向导 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux.png" width="100%" align="top" alt="商机合并向导 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-crm)

</details>

改负责人时优先检查团队归属。

**试一试**　改给 Noah 后，将团队切到 West 再合并，随后撤销。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-crm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-days"></a>

### 批量休假审批

**人力资源管理**　·　主管　·　批量选择表

怎样确认所选申请都能执行同一动作？

**同一步操作**　保留 Noah 并勾选 Ivy

<a name="pair-days"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design.png" width="49%" align="top" alt="批量休假审批 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-ux.png" width="49%" align="top" alt="批量休假审批 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design.png" width="100%" align="top" alt="批量休假审批 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/days/design-ux.png" width="100%" align="top" alt="批量休假审批 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-days)

</details>

只保留共同动作并解释缺失项。

**试一试**　同时选择 Noah 和 Ivy 时只有取消是共同动作。仅保留待审批后批准，再撤销。

[OrangeHRM · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-days) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/days/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-erp"></a>

### 采购发票取数

**企业资源计划**　·　应付会计　·　单据取数表单

应付会计如何确定取数来源和日期口径？

**同一步操作**　切换到采购收货

<a name="pair-erp"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png" width="49%" align="top" alt="采购发票取数 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png" width="49%" align="top" alt="采购发票取数 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design.png" width="100%" align="top" alt="采购发票取数 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/erp/design-ux.png" width="100%" align="top" alt="采购发票取数 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-erp)

</details>

在取数时标明日期口径及退货限制。

**试一试**　选择收货日期再切回订单，核对两种日期各自保留。加入所选行后撤销。

[ERPNext · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-erp) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/erp/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-hrm"></a>

### 移动端请假

**人力资源管理**　·　员工　·　移动表单

员工什么时候需要另选半天假日期？

**同一步操作**　选择半天假

<a name="pair-hrm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png" width="49%" align="top" alt="移动端请假 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png" width="49%" align="top" alt="移动端请假 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png" width="100%" align="top" alt="移动端请假 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png" width="100%" align="top" alt="移动端请假 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-hrm)

</details>

根据起止日期约束半天日期。

**试一试**　选 7 月 15 日提交，撤销后缩短区间，检查越界日期能否通过。

[Frappe HR · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-hrm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-inv"></a>

### 装配物料清单对比

**产品生命周期管理**　·　设计工程师　·　双栏对照

两个装配件的重复零件怎样对照？

**同一步操作**　仅查看差异

<a name="pair-inv"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design.png" width="49%" align="top" alt="装配物料清单对比 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux.png" width="49%" align="top" alt="装配物料清单对比 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design.png" width="100%" align="top" alt="装配物料清单对比 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux.png" width="100%" align="top" alt="装配物料清单对比 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-inv)

</details>

比较数量时保留两侧位号。

**试一试**　仅查看差异，R-2 增加两件，R-1 从差异结果隐藏。

[InvenTree · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-inv) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/inv/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-leave"></a>

### 休假审批卡片

**人力资源管理**　·　主管　·　审批卡片

不同审批阶段会显示哪个审批动作？

**同一步操作**　切换到核准阶段

<a name="pair-leave"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design.png" width="49%" align="top" alt="休假审批卡片 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-ux.png" width="49%" align="top" alt="休假审批卡片 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design.png" width="100%" align="top" alt="休假审批卡片 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/leave/design-ux.png" width="100%" align="top" alt="休假审批卡片 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-leave)

</details>

把审核阶段与可用决策放在一起。

**试一试**　对照 AL-807 的核准和拒绝。展开附件后应保留选择。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-leave) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/leave/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-met"></a>

### 查询提醒

**商业智能**　·　分析师　·　提醒配置

分析师如何分清触发方向和检查频率？

**同一步操作**　选择低于目标

<a name="pair-met"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design.png" width="49%" align="top" alt="查询提醒 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux.png" width="49%" align="top" alt="查询提醒 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design.png" width="100%" align="top" alt="查询提醒 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux.png" width="100%" align="top" alt="查询提醒 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-met)

</details>

在保存前一并复核方向与检查频率。

**试一试**　设目标为 80、周期为每天，保存前核对低于目标的触发方向。

[Metabase · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-met) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/met/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-oa"></a>

### 审批退回与拒绝

**办公自动化**　·　审批人　·　审批决策表单

审批人如何把任务退回到指定节点？

**同一步操作**　选择退回

<a name="pair-oa"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png" width="49%" align="top" alt="审批退回与拒绝 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png" width="49%" align="top" alt="审批退回与拒绝 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png" width="100%" align="top" alt="审批退回与拒绝 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png" width="100%" align="top" alt="审批退回与拒绝 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-oa)

</details>

展示退回目标并分开拒绝与修订。

**试一试**　选择部门经理，修改理由后退回。核对目标节点并撤销。

[芋道 Yudao · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-oa) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-plm"></a>

### 物料清单级联签入

**产品生命周期管理**　·　设计工程师　·　版本对话框

取消填写修订说明会终止级联签入吗？

**同一步操作**　打开级联签入

<a name="pair-plm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png" width="49%" align="top" alt="物料清单级联签入 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png" width="49%" align="top" alt="物料清单级联签入 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png" width="100%" align="top" alt="物料清单级联签入 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png" width="100%" align="top" alt="物料清单级联签入 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-plm)

</details>

区分取消签入与跳过说明。

**试一试**　取消后核对签出人，再打开并跳过说明，完成无说明签入。

[DocDokuPLM · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-plm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-qms"></a>

### 质检判定规则

**质量管理系统**　·　质检员　·　测量记录表

质检员怎样区分漏填读数和测量超限？

**同一步操作**　检查缺失读数

<a name="pair-qms"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png" width="49%" align="top" alt="质检判定规则 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png" width="49%" align="top" alt="质检判定规则 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png" width="100%" align="top" alt="质检判定规则 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png" width="100%" align="top" alt="质检判定规则 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-qms)

</details>

判定上下界前先定位缺失值。

**试一试**　先留空 B，再填 10.2，记录并撤销。试填 10.3 比较超限结果。

[ERPNext · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-qms) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-quality"></a>

### 纠正与预防措施

**质量管理系统**　·　质量工程师　·　修订表单

保存预防措施是否会关闭评审？

**同一步操作**　选择预防措施

<a name="pair-quality"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design.png" width="49%" align="top" alt="纠正与预防措施 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux.png" width="49%" align="top" alt="纠正与预防措施 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design.png" width="100%" align="top" alt="纠正与预防措施 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux.png" width="100%" align="top" alt="纠正与预防措施 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-quality)

</details>

分开措施类型与只读状态。

**试一试**　填写预防计划并保存，确认关联评审仍在处理中。

[ERPNext · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-quality) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/quality/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-sales"></a>

### 线索同步失败

**客户关系管理**　·　销售运营　·　日志检查器

销售运营人员能重试哪条同步记录？

**同一步操作**　检查重试条件

<a name="pair-sales"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png" width="49%" align="top" alt="线索同步失败 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png" width="49%" align="top" alt="线索同步失败 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png" width="100%" align="top" alt="线索同步失败 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png" width="100%" align="top" alt="线索同步失败 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-sales)

</details>

分离原因和技术详情，限制重复重试。

**试一试**　对比 eu_1 和 EU，修正区域后重试并核对日志状态。

[Frappe CRM · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-sales) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-scm"></a>

### 采购计划与入库

**供应链管理**　·　采购员　·　状态时间线

采购执行完成时，库存是否已经增加？

**同一步操作**　选择已执行

<a name="pair-scm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png" width="49%" align="top" alt="采购计划与入库 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png" width="49%" align="top" alt="采购计划与入库 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png" width="100%" align="top" alt="采购计划与入库 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png" width="100%" align="top" alt="采购计划与入库 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-scm)

</details>

在时间线上区分已执行与库存已增加。

**试一试**　比较已执行和已关闭。此演示中只有已关闭会增加 45 件库存。

[frePPLe · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-supply"></a>

### 补货规则

**供应链管理**　·　补货计划员　·　可编辑表格

计划员能否改写建议订购量？

**同一步操作**　开启自动补货

<a name="pair-supply"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design.png" width="49%" align="top" alt="补货规则 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux.png" width="49%" align="top" alt="补货规则 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design.png" width="100%" align="top" alt="补货规则 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux.png" width="100%" align="top" alt="补货规则 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-supply)

</details>

说明数量锁定原因并保留手动值。

**试一试**　手动填 19，切到自动核对结果 30，再切回确认手动值仍为 19。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-supply) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/UX.md) · [↑ 目录](#user-content-examples)

<a name="field"></a>

## 现场作业

| 岗位 | 任务 | 参考项目 |
| --- | --- | --- |
| 生产计划员 | [制造单排程与生产](#user-content-example-make) | Odoo |
| 报工员 | [生产报工审核](#user-content-example-mes) | KTG MES |
| 仓管员 | [调拨预留与确认](#user-content-example-pick) | Odoo |
| 拣货员 | [扫码拣货](#user-content-example-scan) | ERPNext |
| 仓管员 | [调拨完结](#user-content-example-stock) | InvenTree |
| 拣货员 | [出库拣货分配](#user-content-example-wms) | OpenBoxes |

<a name="example-make"></a>

### 制造单排程与生产

**制造执行系统**　·　生产计划员　·　单据状态栏

无待消耗组件时生产动作有何变化？

**同一步操作**　核对无组件生产

<a name="pair-make"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design.png" width="49%" align="top" alt="制造单排程与生产 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux.png" width="49%" align="top" alt="制造单排程与生产 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design.png" width="100%" align="top" alt="制造单排程与生产 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux.png" width="100%" align="top" alt="制造单排程与生产 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-make)

</details>

继续之前可以直接回到组件核对。

**试一试**　返回组件核对，确认尚未完工。重新选择无组件并确认提示。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-make) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-mes"></a>

### 生产报工审核

**制造执行系统**　·　报工员　·　数量录入台

报工员能否在提交前发现数量超过计划？

**同一步操作**　核对报工数量

<a name="pair-mes"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png" width="49%" align="top" alt="生产报工审核 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png" width="49%" align="top" alt="生产报工审核 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png" width="100%" align="top" alt="生产报工审核 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png" width="100%" align="top" alt="生产报工审核 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-mes)

</details>

在两项旁显示合计，定位未填数量。

**试一试**　把不合格数改为 6 触发超计划提示，改为 4 后提交合计 50 件。

[KTG MES · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-mes) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-pick"></a>

### 调拨预留与确认

**仓储管理系统**　·　仓管员　·　单据状态栏

何时应突出确认调拨而非预留？

**同一步操作**　查看预留步骤

<a name="pair-pick"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png" width="49%" align="top" alt="调拨预留与确认 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png" width="49%" align="top" alt="调拨预留与确认 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png" width="100%" align="top" alt="调拨预留与确认 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png" width="100%" align="top" alt="调拨预留与确认 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-pick)

</details>

区分预留库存与确认移动。

**试一试**　预留 12 件。确认调拨前移动量应为零，确认后撤销。

[Odoo · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-scan"></a>

### 扫码拣货

**仓储管理系统**　·　拣货员　·　扫码工作台

扫描能否增加计划外的物料？

**同一步操作**　开启手动拣货

<a name="pair-scan"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design.png" width="49%" align="top" alt="扫码拣货 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-ux.png" width="49%" align="top" alt="扫码拣货 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design.png" width="100%" align="top" alt="扫码拣货 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scan/design-ux.png" width="100%" align="top" alt="扫码拣货 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-scan)

</details>

说明扫描能否新增行以及数量去向。

**试一试**　输入 BX-70，对比手动与计划模式，处理后撤销新增行。

[ERPNext · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scan) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scan/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-stock"></a>

### 调拨完结

**仓储管理系统**　·　仓管员　·　页签详情

什么条件下可以完结调拨？

**同一步操作**　查看已签发状态

<a name="pair-stock"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design.png" width="49%" align="top" alt="调拨完结 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux.png" width="49%" align="top" alt="调拨完结 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design.png" width="100%" align="top" alt="调拨完结 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux.png" width="100%" align="top" alt="调拨完结 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-stock)

</details>

保留分配上下文并显示完结条件。

**试一试**　打开已分配页签，完结已签发调拨，核对页签名称。撤销恢复分配视图。

[InvenTree · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-stock) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/stock/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-wms"></a>

### 出库拣货分配

**仓储管理系统**　·　拣货员　·　批次分配表

哪个批次有足够的可用库存满足拣货数量？

**同一步操作**　修改批次分配

<a name="pair-wms"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png" width="49%" align="top" alt="出库拣货分配 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png" width="49%" align="top" alt="出库拣货分配 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png" width="100%" align="top" alt="出库拣货分配 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png" width="100%" align="top" alt="出库拣货分配 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-wms)

</details>

在改数量时保持批次和效期对齐。

**试一试**　切到 B-08。原数量 4 超过可用量 3。改成 3 保存，撤销后保留批次。

[OpenBoxes · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/UX.md) · [↑ 目录](#user-content-examples)

<a name="service"></a>

## 服务与协作

| 岗位 | 任务 | 参考项目 |
| --- | --- | --- |
| 项目负责人 | [问题状态与分派](#user-content-example-pm) | Redmine |
| 服务台专员 | [服务工单优先级](#user-content-example-serv) | GLPI |
| 服务台专员 | [批量回复工单](#user-content-example-ticket) | Frappe Helpdesk |

<a name="example-pm"></a>

### 问题状态与分派

**项目管理**　·　项目负责人　·　问题表单

什么时候可以把问题指派给自己？

**同一步操作**　查看指派给我

<a name="pair-pm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design.png" width="49%" align="top" alt="问题状态与分派 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux.png" width="49%" align="top" alt="问题状态与分派 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design.png" width="100%" align="top" alt="问题状态与分派 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux.png" width="100%" align="top" alt="问题状态与分派 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-pm)

</details>

显示可分派条件并保留优先级。

**试一试**　设置高优先级，切换接手资格。负责人变化时优先级应保留。

[Redmine · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pm) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-serv"></a>

### 服务工单优先级

**IT 服务管理**　·　服务台专员　·　联动选择器

紧急度与影响范围如何影响优先级？

**同一步操作**　调整影响范围

<a name="pair-serv"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design.png" width="49%" align="top" alt="服务工单优先级 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux.png" width="49%" align="top" alt="服务工单优先级 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design.png" width="100%" align="top" alt="服务工单优先级 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux.png" width="100%" align="top" alt="服务工单优先级 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-serv)

</details>

显示演示优先级矩阵，方便核对联动结果。

**试一试**　切至团队影响，再选紧急，对照示例矩阵登记 P1。

[GLPI · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-serv) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/UX.md) · [↑ 目录](#user-content-examples)

<a name="example-ticket"></a>

### 批量回复工单

**客户支持**　·　服务台专员　·　消息编辑器

哪些工单会收到这条回复及其附件？

**同一步操作**　核对回复范围

<a name="pair-ticket"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design.png" width="49%" align="top" alt="批量回复工单 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-ux.png" width="49%" align="top" alt="批量回复工单 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design.png" width="100%" align="top" alt="批量回复工单 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/ticket/design-ux.png" width="100%" align="top" alt="批量回复工单 · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-pair-ticket)

</details>

复用草稿前先核对接收范围。

**试一试**　附上 FAQ，取消勾选 Ivy 后重新复核。模拟发送前应只剩 HD-74。

[Frappe Helpdesk · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Enterprise-ticket) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/ticket/UX.md) · [↑ 目录](#user-content-examples)
