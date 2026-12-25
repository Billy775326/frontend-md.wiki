**Bulk leave review · 批量休假审批**

Which actions apply to every selected request? · 怎样确认所选申请都能执行同一动作？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Human Resource Management (HRM) · 人力资源管理

**Role · 岗位**　Supervisor · 主管　　**Design language · 设计语言**　Selectable rows · 批量选择表

<a name="pair"></a>

**Same action · 同一步操作**　Select Ivy alongside Noah · 保留 Noah 并勾选 Ivy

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

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Display the selection count above the requests. Put actions for the selection below the rows. · 在申请表上方显示勾选数量，表格下方提供所选申请的处理动作。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Show only common decisions and explain the missing ones. · 只保留共同动作并解释缺失项。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#days` · Bulk leave review · 批量休假审批

**Try it · 试一试**　With Noah and Ivy selected, only cancellation is shared. Keep pending requests, approve and undo. · 同时选择 Noah 和 Ivy 时只有取消是共同动作。仅保留待审批后批准，再撤销。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Queue decisions · 队列处理](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/queue.md)　Put common actions beside the selected count. Narrowing a mixed batch to pending requests must reveal who leaves the selection before approval.

批量工具栏只放共同动作，缩小范围时先说明被排除人员。

- **Selection · 选集**　Keep the selected scope visible. · 持续显示选择范围。

- **Common actions · 共同动作**　Show which conditions prevent approval. · 说明哪些条件阻止批量批准。

- **Confirmation · 确认**　Allow cancellation without losing the selection. · 取消确认时保留选择。

## See also · 参见

[Leave application · 移动端请假](https://github.com/Billy775326/frontend-md/wiki/Enterprise-hrm) · [Time off review · 休假审批卡片](https://github.com/Billy775326/frontend-md/wiki/Enterprise-leave)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[OrangeHRM · 230e9cfb](https://github.com/orangehrm/orangehrm/tree/230e9cfbe33c45a81e0186d5077709171cea2c7e) · [File change · 文件变更 2024-07-01](https://github.com/orangehrm/orangehrm/commit/5e6c96d4ab2b8e6b33518bc34b2fa31366a0727d) · [Reference · 项目参考](https://help.orangehrm.com/hc/en-us/articles/360036161154-How-to-Assign-Approve-Cancel-Leave-Requests)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/days/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/days/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/days/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/days/demo.js)
