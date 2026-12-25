**Bulk replies · 批量回复工单**

Which tickets will receive this reply and its attachment? · 哪些工单会收到这条回复及其附件？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Customer Support · 客户支持

**Role · 岗位**　Service agent · 服务台专员　　**Design language · 设计语言**　Message composer · 消息编辑器

<a name="pair"></a>

**Same action · 同一步操作**　Review reply scope · 核对回复范围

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

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Put selected tickets beside the reply and optional attachment. Review the scope below. · 把工单选集和回复正文、附件并排放置，下方复核范围。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Review the selection before reusing a draft. · 复用草稿前先核对接收范围。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#ticket` · Bulk replies · 批量回复工单

**Try it · 试一试**　Attach the FAQ, deselect Ivy and review again. Only HD-74 should remain before simulated sending. · 附上 FAQ，取消勾选 Ivy 后重新复核。模拟发送前应只剩 HD-74。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Place recipient scope next to the shared reply and attachment. Any selection change invalidates the audience preview before sending.

共享回复和附件旁核对接收人，勾选变化后重新预览。

- **Draft · 回复草稿**　Flag a change in recipients before reusing a draft. · 重用草稿时提示接收范围是否变化。

- **Upload · 逐单上传**　Identify any failed attachment by ticket before retrying. · 重试前按工单指出附件失败位置。

- **Reply · 提交回复**　Confirm selection scope before sending and reconcile results after timeout. · 发送前复核选集，超时后先核实结果。

## See also · 参见

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Frappe Helpdesk · 5e185387](https://github.com/frappe/helpdesk/tree/5e1853875e60c480a2758f6d4e96e5170e9ce03d) · [File change · 文件变更 2026-09-12](https://github.com/frappe/helpdesk/commit/7cb87d7185c3b517c82f8fb3e6fb2b9b42524e8b) · [Reference · 项目参考](https://github.com/frappe/helpdesk/tree/5e1853875e60c480a2758f6d4e96e5170e9ce03d)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/ticket/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/ticket/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/ticket/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/ticket/demo.js)
