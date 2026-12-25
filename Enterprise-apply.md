**Leave workflow · 请假发起与修订**

Does editing a request launch another approval? · 修改申请是否会重新发起流程？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Office Automation (OA) · 办公自动化

**Role · 岗位**　Employee · 员工　　**Design language · 设计语言**　Revision form · 修订表单

<a name="pair"></a>

**Same action · 同一步操作**　Switch to revision · 切换到修订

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

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Compare the original and revised request before following the submission branch. · 沿表单校验、发起选人和编辑差异查看两种提交路径。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Retain the draft and show exactly which fields changed. · 保留输入并标出实际变动字段。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#apply` · Leave workflow · 请假发起与修订

**Try it · 试一试**　Move the end date back to July 10 to remove the change. Restore July 11 and save the revision. · 将结束日改回 7 月 10 日清除差异，再改为 11 日并保存修订。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Compare revised dates against the submitted leave request. Returning the end date to its original value removes that difference without restarting approval.

复核修订只看相对原单的变化，日期改回去应消除差异。

- **Request · 日期校验**　Keep the original interval visible during revision. · 修订时保留原时段供核对。

- **Start · 发起选人**　Locate the node with an empty reviewer selection. · 缺审批人时定位到具体节点。

- **Revise · 差异保存**　Label the action as saving changes and show a short difference summary. · 按钮标注保存修改，提交前列出变更项。

## See also · 参见

[Task decisions · 审批退回与拒绝](https://github.com/Billy775326/frontend-md/wiki/Enterprise-oa)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[芋道 Yudao · 96de5789](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67) · [File change · 文件变更 2026-12-22](https://github.com/yudaocode/yudao-ui-admin-vue3/commit/e197572cfff29c73502c73f89cb764d5db0abf2e) · [Reference · 项目参考](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/demo.js)
