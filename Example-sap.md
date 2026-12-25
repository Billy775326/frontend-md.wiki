**SAP · 采购审批**

**Approve a purchase request**　Show the approval gap on the request before opening review. Route the exception to finance and keep requester and amount together. 打开审批前先算出超额部分，列明申请方和财务转交路径，超限不允许直接批准。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　这张采购申请是否在你的权限内？差额是多少，应由谁接手？

<a name="example-sap"></a>

**Same action · 同一步操作**　`Review request` → `Outside your limit`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png" width="49%" align="top" alt="SAP · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png" width="49%" align="top" alt="SAP · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png" width="100%" align="top" alt="SAP · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png" width="100%" align="top" alt="SAP · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-sap)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Purchase approval**
>
> Review an equipment request against your personal approval limit.

**Base example · 基础示例**　`Review request` → `Outside your limit`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Reference | Requester | Total
PO-48 | Studio team | $3,620
Outside your limit
Your approval limit is $2,000. Finance review required.
Return to queue
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sap/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sap-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L150)

**Visual reference · 视觉参考**　Restrained white panels, gray chrome and a single blue accent favor structured review.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　灰白审批区集中申请人、金额和例外，超出权限时解释限制。

**Same action · 同一步操作**　`Review request` → `Outside your limit`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
PO-48
Limit exceeded
Finance review
Check approval gap
Delegated limit · $2,000
Finance approval needed above this amount.
Reference | Requester | Total
PO-48 | Studio team | $3,620
Outside your limit
Your approval limit is $2,000. Finance review required.
Return to queue
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/sap/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sap-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L179)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A delegated approver needs to determine the authority gap before routing a purchase.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sap`

Reset before each trial. Keep the steps within a trial together. Open **Request details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　进入申请，计算超出额度的部分，返回队列前说明由谁处理。

`Review request` → `Check approval gap` → `Close calculation` → `Return to queue`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L111)

**Separate trial · 重置后另试**

**UX.md**　`Check approval gap` → `$1,620 over limit`　·　Undo / 返回　`Close calculation`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close calculation
$1,620 over limit
Studio team · PO-48$3,620 − $2,000 · Route to Finance
Delegated limit · $2,000
Finance approval needed above this amount.
Reference | Requester | Total
PO-48 | Studio team | $3,620
Review request
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Keep the approval decision beside amount and exceptions. When authority is insufficient, replace approval with the eligible escalation route.

金额和例外紧邻审批，越权时提供可用升级路径。

Keep requester, amount and exceptions together. Enable the approval step only for an eligible reviewer.

**Trade-off · 取舍**　Immediate approvals in the list skip the exception context.

**Check in your project · 项目验收**　Open a request outside the reviewer's scope. Explain the restriction and verify no approval is offered.

**Study prompt · 用户验证**　For expense policies evaluate currency and role together. Ask who can act and reject any answer that treats review as approval.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Resend](https://github.com/Billy775326/frontend-md/wiki/Example-resend) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-sap) · [Slack →](https://github.com/Billy775326/frontend-md/wiki/Example-slack)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/sap.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L581) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-sap)
