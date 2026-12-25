**Issue assignment · 问题状态与分派**

When can an issue be assigned to the current user? · 什么时候可以把问题指派给自己？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Project Management (PM) · 项目管理

**Role · 岗位**　Project lead · 项目负责人　　**Design language · 设计语言**　Issue form · 问题表单

<a name="pair"></a>

**Same action · 同一步操作**　Inspect self-assignment · 查看指派给我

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

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Put priority and self-assignment eligibility on the same issue form. · 优先级与接手资格放在同一个问题表单里。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Show eligibility beside the owner and retain priority. · 显示可分派条件并保留优先级。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#pm` · Issue assignment · 问题状态与分派

**Try it · 试一试**　Set high priority and toggle eligibility. Check that priority survives while the assignee changes. · 设置高优先级，切换接手资格。负责人变化时优先级应保留。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Place assignee eligibility near the status selector. A status that prevents reassignment should leave the independent priority choice intact.

状态影响分派资格，优先级独立保留。

- **Status · 状态变更**　Expose the transition reason without hovering. · 无需悬停即可阅读状态变更限制。

- **Priority · 优先级**　Preserve the selection on status refresh. · 刷新状态字段时保留已选优先级。

- **Assignment · 指派给我**　Show the selected owner when the shortcut disappears. · 快捷入口消失时明确显示选中的负责人。

## See also · 参见

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Redmine · 71482a88](https://github.com/redmine/redmine/tree/71482a889ea6c7a120fd13b9c53026e156927c2e) · [File change · 文件变更 2026-12-10](https://github.com/redmine/redmine/commit/a929e35b0958a2ef4d4563d12f648bbaf4f9efb5) · [Reference · 项目参考](https://github.com/redmine/redmine/tree/71482a889ea6c7a120fd13b9c53026e156927c2e)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/demo.js)
