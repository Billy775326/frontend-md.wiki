[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Administration · 系统管理

# ADMIN · Scoped access · 管理员授权与审计

> Kai 需要核对东仓数量。只给他完成这项工作所需的能力，再收回权限并证明结果。

<a name="pair"></a>

**Same step · 截图节点**　Preview East reader for U-032

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design.png" width="49%" align="top" alt="ADMIN · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux.png" width="49%" align="top" alt="ADMIN · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design.png" width="100%" align="top" alt="ADMIN · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/admin/design-ux.png" width="100%" align="top" alt="ADMIN · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

The preview exposes both unchanged denials and the new read capability. 对照授权前后，库存修改与西仓读取仍拒绝。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/admin/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **ADMIN**

West → Preview grant → East → Preview grant → Cancel → Preview grant → Grant reader → Read East → Adjust East → Read West → Review revocation → Revoke reader → Read East

West is blocked. After granting, only East read works. After revocation it fails too. The blocked, granted and revoked events remain until reset.

## Decision · 设计取舍

One checkbox per role hides its effective capabilities. Preview the allowed change and the two remaining denials. Cancel has no side effect. Revocation requires another review.

先检查代管范围，再预览实际变化。允许模拟本人以外的目标账号能做什么，不能用管理员自己的能力代替被授权人的能力。撤销后清除旧模拟结果，保留审计顺序。

## Sources and scope · 来源与边界

[Microsoft Entra · Role assignment scope](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/best-practices)

Role guidance emphasizes permission, scope and time. The fixture simulates one direct grant for a single session without inheritance or real identity integration.

接入时在服务端逐次校验管理员权限、租户、目标账号、组织范围与授权有效期。合并继承权限后返回实际结果，写入审计记录并核对撤销是否传播。离线界面不提供安全保证。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
