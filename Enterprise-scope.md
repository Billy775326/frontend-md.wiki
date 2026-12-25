**Department access · 角色部门数据范围**

What happens to selected departments outside custom scope? · 切出自定义范围后，部门选择如何提交？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　System Administration · 系统管理

**Role · 岗位**　Access administrator · 权限管理员　　**Design language · 设计语言**　Scope tree · 范围树

<a name="pair"></a>

**Same action · 同一步操作**　Select custom departments · 选择自定义部门

<a name="pair-scope"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-en.png" width="49%" align="top" alt="Department access · 角色部门数据范围 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux-en.png" width="49%" align="top" alt="Department access · 角色部门数据范围 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-en.png" width="100%" align="top" alt="Department access · 角色部门数据范围 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux-en.png" width="100%" align="top" alt="Department access · 角色部门数据范围 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-scope)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Read role identity and scope above the conditional department tree. · 部门树上方保留角色标识与数据范围。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Separate expansion from selection and explain the submitted scope. · 区分展开与选择，说明实际提交范围。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#scope` · Department access · 角色部门数据范围

**Try it · 试一试**　Collapse and expand the tree. East stays selected. Clear both departments to check the empty-selection guard. · 收起再展开，East 应保持选中。清空勾选后核对保存限制。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Give the tree disclosure and department checkbox separate names. A collapsed branch keeps its selection in the submitted scope summary.

展开与勾选各自命名，折叠分支仍计入提交范围。

- **Role · 角色定位**　Keep the role code visible while editing a long tree. · 浏览长树时固定角色标识。

- **Departments · 部门树**　Separate expansion from selection and announce selection changes. · 展开与全选拉开距离，播报选中变化。

- **Submit · 提交范围**　Warn before switching away from a populated custom selection. · 切出已有勾选的自定义范围前说明提交影响。

## See also · 参见

[Role mappings · 直接与继承角色](https://github.com/Billy775326/frontend-md/wiki/Enterprise-admin) · [Organization members · 组织成员角色](https://github.com/Billy775326/frontend-md/wiki/Enterprise-org)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[芋道 Yudao · 96de5789](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67) · [File change · 文件变更 2026-12-22](https://github.com/yudaocode/yudao-ui-admin-vue3/commit/b4fe03de77de1383a86a965aeb2d7f37f81ae1e6) · [Reference · 项目参考](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/demo.js)
