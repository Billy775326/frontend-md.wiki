[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Self-service · 员工自助

# HRM · Leave request · 员工请假

> 本周有两天年假余额。先考虑三天，再调整到可以提交的日期。主管还没处理时剩几天？

<a name="pair"></a>

**Same step · 截图节点**　Select March 10 and 11 with March 9 already selected

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png" width="49%" align="top" alt="HRM · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png" width="49%" align="top" alt="HRM · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png" width="100%" align="top" alt="HRM · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png" width="100%" align="top" alt="HRM · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

The picker shows one excess day and offers last-selection undo. 选三天立即提示超一天，支持撤回最近选择。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **HRM**

Select Tue and Wed → Remove last selection (or clear Wed) → Review dates → Change dates → Review dates → Request leave

LV-72 awaits Evan Park for March 9 and 10. Two days are still available. Ask whether the employee believes any leave has already been deducted.

## Decision · 设计取舍

A submit-time warning alone makes the employee count days again. Calculate the projection during selection. Undo the last addition even if dates were selected out of order.

用勾号和按下状态标记选中日。超额时保留选择并说明超出天数。返回修改时日期不丢，回执将待审批与实际扣减分开。

## Sources and scope · 来源与边界

[Frappe HR · Leave application](https://docs.frappe.io/hr/leave-application)

Leave requests identify dates, balances and an approver. Deduction follows approval in the referenced flow. The example restricts selection to one fictional five-day week.

人事管理员维护假别、假期日历和额度。真实系统要隔离员工数据，提交时复核并发申请与余额。半天、跨假期和薪资结算另建规则。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
