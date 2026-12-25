**Organization members · 组织成员角色**

How can an administrator recognize a synchronized role? · 怎样判断角色是否受身份源管理？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　System Administration · 系统管理

**Role · 岗位**　Organization admin · 组织管理员　　**Design language · 设计语言**　Editable grid · 可编辑表格

<a name="pair"></a>

**Same action · 同一步操作**　Inspect identity sync · 查看身份源同步

<a name="pair-org"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-en.png" width="49%" align="top" alt="Organization members · 组织成员角色 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux-en.png" width="49%" align="top" alt="Organization members · 组织成员角色 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-en.png" width="100%" align="top" alt="Organization members · 组织成员角色 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/org/design-ux-en.png" width="100%" align="top" alt="Organization members · 组织成员角色 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-org)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Place identity source and role controls together. Keep organization removal separate. · 身份来源与角色控件相邻，移出组织另设入口。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Keep the lock reason visible without hovering. · 直接展示锁定原因，无需悬停。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#org` · Organization members · 组织成员角色

**Try it · 试一试**　Check why the role is locked. Start removing Billy and cancel. Switching sync off restores role editing. · 查看锁定原因，打开移除确认后取消。关闭同步后可改角色。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Temporary dialog · 临时弹窗](https://github.com/Billy775326/frontend-md/blob/main/patterns/overlays/dialog.md)　Keep the identity source beside the locked role. A removal dialog names the organization and restores the member row on cancellation.

角色锁定处展示身份来源，移除确认标明组织，取消回成员行。

- **Role picker · 角色选择**　Keep role scope visible during edits. · 修改时保留角色范围。

- **Synchronization · 身份同步**　Explain the lock without hover. · 直接显示锁定原因。

- **Removal · 移除**　Keep removal away from role changes. · 将移除与角色调整分开。

## See also · 参见

[Role mappings · 直接与继承角色](https://github.com/Billy775326/frontend-md/wiki/Enterprise-admin) · [Department access · 角色部门数据范围](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scope)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Grafana · 58acf8a9](https://github.com/grafana/grafana/tree/58acf8a9174c51f1011e78e40b6adb6c6314f55f) · [File change · 文件变更 2026-12-10](https://github.com/grafana/grafana/commit/669bc408a23c419ff8bd6464743969004777dd77) · [Reference · 项目参考](https://github.com/grafana/grafana/tree/58acf8a9174c51f1011e78e40b6adb6c6314f55f)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/org/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/org/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/org/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/org/demo.js)
