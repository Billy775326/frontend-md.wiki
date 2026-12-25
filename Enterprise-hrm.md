**Leave application · 移动端请假**

When must an employee choose a half-day date? · 员工什么时候需要另选半天假日期？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Human Resource Management (HRM) · 人力资源管理

**Role · 岗位**　Employee · 员工　　**Design language · 设计语言**　Mobile form · 移动表单

<a name="pair"></a>

**Same action · 同一步操作**　Request a half day · 选择半天假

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

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Keep the date range and half-day toggle in one mobile form. Reveal the period only when needed. · 在同一个移动表单内填写起止日期和半天开关，仅在需要时展开时段。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Constrain the half-day picker to the chosen interval. · 根据起止日期约束半天日期。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#hrm` · Leave application · 移动端请假

**Try it · 试一试**　Choose July 15 and submit. Undo, then shorten the interval and check whether the now-invalid date can pass. · 选 7 月 15 日提交，撤销后缩短区间，检查越界日期能否通过。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Constrain the phone date picker to the leave interval. If the interval shrinks, flag the old half day and require a valid replacement.

手机端半天日期受请假区间约束，越界时让申请人重选。

- **Date range · 起止日期**　Mark the automatic value and keep an explicit choice on further edits. · 标明自动填入的结束日，修改开始日后保留手选日期并就地指出冲突。

- **Half day · 半天假**　Show the allowed interval next to the picker and return focus there if the range invalidates it. · 跨日时就近展示可选范围，区间收窄造成日期失效时把焦点送回日期控件。

- **Leave balance · 时长与余额**　Label the balance period and show a pending recalculation when dates change. · 标出余额所属时点，改日期后提示正在重算，避免把旧余额当成新结果。

## See also · 参见

[Bulk leave review · 批量休假审批](https://github.com/Billy775326/frontend-md/wiki/Enterprise-days) · [Time off review · 休假审批卡片](https://github.com/Billy775326/frontend-md/wiki/Enterprise-leave)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Frappe HR · 740d08f5](https://github.com/frappe/hrms/tree/740d08f52b48adebb2e44ceae254a21861c2a7dc) · [File change · 文件变更 2026-06-22](https://github.com/frappe/hrms/commit/d66082a4c530bade3e7e6c48f61fd2e3af9b4c58) · [Reference · 项目参考](https://docs.frappe.io/hr/leave-application)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/hrm/demo.js)
