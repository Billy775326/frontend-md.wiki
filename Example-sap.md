[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# SAP · 采购审批

**Approve a purchase request**

**给参与者的任务**　这张采购申请是否在你的权限内？差额是多少，应由谁接手？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A delegated approver needs to determine the authority gap before routing a purchase.

**体验目标**　灰白审批区集中申请人、金额和例外，超出权限时解释限制。

Both images show the result of **Review request**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sap-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sap/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L150)

[![SAP · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png)

**Visual reference · 视觉参考**　Restrained white panels, gray chrome and a single blue accent favor structured review.

## DESIGN.md + UX.md

Show the approval gap on the request before opening review. Route the exception to finance and keep requester and amount together. 打开审批前先算出超额部分，列明申请方和财务转交路径，超限不允许直接批准。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sap-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/sap/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L179)

[![SAP · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sap`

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

## Review · 设计评审

Keep requester, amount and exceptions together. Enable the approval step only for an eligible reviewer.

**Trade-off · 取舍**　Immediate approvals in the list skip the exception context.

**Check in your project · 项目验收**　Open a request outside the reviewer's scope. Explain the restriction and verify no approval is offered.

**Study prompt · 用户验证**　For expense policies evaluate currency and role together. Ask who can act and reject any answer that treats review as approval.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/sap.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L581) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Resend](https://github.com/Billy775326/frontend-md/wiki/Example-resend) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Slack →](https://github.com/Billy775326/frontend-md/wiki/Example-slack)
