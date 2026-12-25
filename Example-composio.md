**Composio · 外部工具接入**

**Connect an integration**　Translate requested access into a read and write summary beside the target account. After cancellation show that neither permission was granted. 按读写分解本次授权，取消后显示未授予任何权限，防止把申请当成已连接。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　想看日历连接会索取哪些权限，但暂时不授予。退出后对方能读到什么？

<a name="example-composio"></a>

**Same action · 同一步操作**　`Cancel authorization` → `Disconnected`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png" width="49%" align="top" alt="Composio · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png" width="49%" align="top" alt="Composio · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png" width="100%" align="top" alt="Composio · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png" width="100%" align="top" alt="Composio · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-composio)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Connect a calendar**
>
> Review the calendar permissions requested for this workspace.

**Base example · 基础示例**　`Cancel authorization` → `Disconnected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Calendar
Account · demo@example.org
Workspace · Studio
Disconnected
No access granted.
Review access
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/composio/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/composio-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L49)

**Visual reference · 视觉参考**　A concentrated electric blue accent separates deliberate actions from dark technical panels.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色面板先列目标账号与权限，蓝色连接操作取消后保持未连接。

**Same action · 同一步操作**　`Cancel authorization` → `Disconnected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Calendar
Account · demo@example.org
Workspace · Studio
Disconnected
No access granted.
Review access
Review permission scope
Requested
Calendar read
Granted
None
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/composio/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/composio-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L47)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A workspace owner wants to back out of a calendar authorization without granting even partial access.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#composio`

Reset before each trial. Keep the steps within a trial together. Open **Access details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Access details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　检查读取范围，取消授权，重新查看账号，核对实际授权状态。

`Review permission scope` → `Cancel authorization` → `Review access`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L28)

**Separate trial · 重置后另试**

**UX.md**　`Review permission scope` → `Read requested`　·　Undo / 返回　`Hide scope`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Calendar
Account · demo@example.org
Workspace · Studio
Requested access
Read calendar events and availability.
Cancel authorization
Hide scope
Calendar | Access
Read | Read requested
Write | None
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Temporary dialog · 临时弹窗](https://github.com/Billy775326/frontend-md/blob/main/patterns/overlays/dialog.md)　Return from authorization to the blue connector trigger. If the provider changes the signed-in account, show the new identity before linking it.

取消授权回到连接按钮，服务商换账号后重核身份。

Show the destination account and requested capabilities before connection. Keep a test action beside the confirmed account.

**Trade-off · 取舍**　An instant connect tile obscures which workspace receives access.

**Check in your project · 项目验收**　Cancel authorization, return and verify the integration is still labeled disconnected.

**Study prompt · 用户验证**　For delegated inbox access name the grant recipient. Ask what the connector may currently read and flag any assumed consent.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← ClickHouse](https://github.com/Billy775326/frontend-md/wiki/Example-clickhouse) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-composio) · [Databricks →](https://github.com/Billy775326/frontend-md/wiki/Example-databricks)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/composio.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L365) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-composio)
