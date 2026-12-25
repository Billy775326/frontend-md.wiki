**Merge opportunities · 商机合并向导**

Who owns the result when several salespeople are involved? · 合并不同销售人员的商机时，归属如何决定？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Customer Relationship Management (CRM) · 客户关系管理

**Role · 岗位**　Sales manager · 销售主管　　**Design language · 设计语言**　Merge wizard · 合并向导

<a name="pair"></a>

**Same action · 同一步操作**　Review reassignment · 复核归属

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

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Compare contacts in the candidate table. Choose the new owner and team below it. · 先在候选表核对联系人，再在下方并排选择新负责人和团队。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Check team membership before accepting an owner change. · 改负责人时优先检查团队归属。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#crm` · Merge opportunities · 商机合并向导

**Try it · 试一试**　Switch the owner to Noah. Match the team to West before merging, then undo the merge. · 改给 Noah 后，将团队切到 West 再合并，随后撤销。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Preview the surviving opportunity and owning team together. Changing the assignee requires a fresh membership check before merging.

合并前核对保留商机与团队，更换负责人后重新检查归属。

- **Merge dialog · 候选对照**　Keep ownership visible while scrolling long candidate lists. · 滚动候选时保留归属栏，防止把某行负责人当成合并结果。

- **Eligibility · 可选范围**　Explain exclusions before asking the reviewer to confirm. · 确认前说明排除原因，允许返回核对原选集。

- **Assignment · 合并后归属**　Flag a recomputed team and ask for review before merging. · 突出联动改变的团队，提交前允许复核。

## See also · 参见

[Lead sync failures · 线索同步失败](https://github.com/Billy775326/frontend-md/wiki/Enterprise-sales)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-02-13](https://github.com/odoo/odoo/commit/22d286b70edb6ecfe4814a2a3a8231998552d6d8) · [Reference · 项目参考](https://github.com/odoo/odoo/tree/HEAD/addons/crm)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/demo.js)
