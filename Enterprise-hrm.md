[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　Odoo · Time off review · 休假审批卡片](https://github.com/Billy775326/frontend-md/wiki/Enterprise-leave)

# HRM / Frappe HR · Leave application · 移动端请假

> When must an employee choose a half-day date?　员工什么时候需要另选半天假日期？

[frappe/hrms · 740d08f5](https://github.com/frappe/hrms/tree/740d08f52b48adebb2e44ceae254a21861c2a7dc) · [File change · 文件变更 2026-06-22](https://github.com/frappe/hrms/commit/d66082a4c530bade3e7e6c48f61fd2e3af9b4c58) · [Project reference · 项目参考](https://docs.frappe.io/hr/leave-application)

**Reading order · 阅读顺序**　Follow the mobile form in date order. Place computed days and remaining leave next to the dates they describe.　沿手机端表单从上到下读取起止日期、半天日期和计算结果，区分请假时长与余额。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png" width="49%" align="top" alt="Frappe HR · Leave application · 移动端请假 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png" width="49%" align="top" alt="Frappe HR · Leave application · 移动端请假 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design.png" width="100%" align="top" alt="Frappe HR · Leave application · 移动端请假 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/hrm/design-ux.png" width="100%" align="top" alt="Frappe HR · Leave application · 移动端请假 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Date range　起止日期

The end date can follow the start date until the employee chooses an end date.　自动填入的结束日可跟随开始日，手动选择的结束日单独处理。

[Form.vue · L129–158](https://github.com/frappe/hrms/blob/740d08f52b48adebb2e44ceae254a21861c2a7dc/frontend/src/views/leave/Form.vue#L129-L158)　`from_date` `to_date` `autoFilledToDate`

### Half day　半天假

The half-day control governs visibility and required state. A one-day range supplies its own date.　半天开关控制日期显隐与必填，单日可自动带入，跨日选择受起止日限制。

[Form.vue · L252–274](https://github.com/frappe/hrms/blob/740d08f52b48adebb2e44ceae254a21861c2a7dc/frontend/src/views/leave/Form.vue#L252-L274)　`half_day` `half_day_date` `from_date` `to_date`

### Leave balance　时长与余额

Duration and balance come from distinct calculations.　时长与可用余额分别计算。

[Form.vue · L211–249](https://github.com/frappe/hrms/blob/740d08f52b48adebb2e44ceae254a21861c2a7dc/frontend/src/views/leave/Form.vue#L211-L249)　`total_leave_days` `leave_balance`

## UX proposals · 体验建议

**Date range　起止日期**　Mark the automatic value and keep an explicit choice on further edits.　标明自动填入的结束日，修改开始日后保留手选日期并就地指出冲突。

**Half day　半天假**　Show the allowed interval next to the picker and return focus there if the range invalidates it.　跨日时就近展示可选范围，区间收窄造成日期失效时把焦点送回日期控件。

**Leave balance　时长与余额**　Label the balance period and show a pending recalculation when dates change.　标出余额所属时点，改日期后提示正在重算，避免把旧余额当成新结果。

**Verify in source · 源码复核**　Locate the single-day shortcut and explain why a multi-day request needs a separate date.　指出单日自动带入的条件及跨日时需要选定半天日期的原因。

**Scope · 边界**　The employee calendar, policy and approval outcome require an authorized HR installation.　实际日历、假期政策和审批结果依赖获授权的人事系统。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　Odoo · Time off review · 休假审批卡片](https://github.com/Billy775326/frontend-md/wiki/Enterprise-leave)
