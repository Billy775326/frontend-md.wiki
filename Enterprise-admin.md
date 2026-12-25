**Role mappings · 直接与继承角色**

Can the administrator remove an inherited role from this table? · 管理员能在当前表格中直接移除继承角色吗？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　System Administration · 系统管理

**Role · 岗位**　Access administrator · 权限管理员　　**Design language · 设计语言**　Role matrix · 角色矩阵

<a name="pair"></a>

**Same action · 同一步操作**　Reveal inherited roles · 显示继承角色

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

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Keep the member and realm above the role matrix. Select direct grants in the first column. · 成员和领域放在角色矩阵上方，直接分配的角色可在首列勾选。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Explain non-selectable rows and the scope of removal. · 解释继承行禁选与撤权范围。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#admin` · Role mappings · 直接与继承角色

**Try it · 试一试**　Remove the direct grant. The inherited role remains disabled and visible. Undo to restore both rows. · 移除直接授权，继承行仍可见且不可选。撤销后应恢复两行。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Keep revoke on the direct grant row and show the inherited route beneath it. To remove inherited access, review the parent assignment and affected members separately.

直接授权可在行内撤回。继承权限须回到来源核对受影响成员。

- **Role origins · 角色来源**　Show an origin label for each instance, even for matching names. · 同名角色逐行标出来源，避免去重后丢失继承关系。

- **Selection rules · 选择限制**　Explain the disabled selection and warn that removing a direct assignment can leave effective access. · 在禁用选择处解释继承关系，移除直接授权前提醒可能仍有有效权限。

- **Assignment scope · 授权范围**　Keep the assignment scope in the picker title during search. · 搜索过程中在标题保留授权范围，避免选错同名角色。

## See also · 参见

[Organization members · 组织成员角色](https://github.com/Billy775326/frontend-md/wiki/Enterprise-org) · [Department access · 角色部门数据范围](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scope)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Keycloak · 7557281e](https://github.com/keycloak/keycloak/tree/7557281e499c75097a37051a31d3b201ce0b3d7d) · [File change · 文件变更 2026-09-15](https://github.com/keycloak/keycloak/commit/f9e4f7587dde73476999a541d780f1f172d1b9b8) · [Reference · 项目参考](https://www.keycloak.org/docs/latest/server_admin/)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/demo.js)
