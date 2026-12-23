[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise)

# Palantir · 运营异常研判

**Investigate an operations exception**

**给参与者的任务**　把库存差异交给运营。接手的人要查哪两条证据？移交是否意味着数量已对上？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　An intake analyst needs to transfer an inventory discrepancy with its evidence attached.

**体验目标**　标题直述异常，证据链接到时间线，转交后保留原案例与依据。

Both images show the result of **Assign to operations**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Inventory variance**
>
> Trace a discrepancy between the loading scan and the receiving count.

**Base example · 基础示例**　`Assign to operations` → `Owner · Operations`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Case 402
12 units unaccounted for
Evidence trail
08:14 · 80 scanned08:20 · 68 received
Owner · Operations
Return to intake
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/palantir-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/palantir/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L33)

[![Palantir · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png)

**Visual reference · 视觉参考**　Declarative editorial headings and compact demonstration links make a clear assertion prominent.

## DESIGN.md + UX.md

Prepare an evidence summary tied to the case number. Update the handoff owner independently of the two original scan events. 转交时用案例号绑定两次扫描与差额，只变更责任人，保留原证据。

**Same action · 同一步操作**　`Assign to operations` → `Owner · Operations`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Case 402
12 missing
Operations
Case 402
12 units unaccounted for
Evidence trail
08:14 · 80 scanned08:20 · 68 received
Owner · Operations
Return to intake
Prepare handoff
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/palantir-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/palantir/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L26)

[![Palantir · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#palantir`

Reset before each trial. Keep the steps within a trial together. Open **Shipment** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Shipment**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　准备交接，分派给运营，再退回受理，检查案例编号和差额。

`Prepare handoff` → `Assign to operations` → `Return to intake`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/enterprise.js#L19)

**Separate trial · 重置后另试**

**UX.md**　`Prepare handoff` → `80 − 68 = 12`　·　Undo / 返回　`Close summary`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Case 402
12 units unaccounted for
Evidence trail
08:14 · 80 scanned08:20 · 68 received
Owner · Intake
Assign to operations
Close summary
402 · Intake
08:14 → 08:20 · 80 − 68 = 12
~~~

</details>

## Review · 设计评审

Lead with a concise exception statement and link its evidence to a timeline. Show ownership before reassignment.

**Trade-off · 取舍**　A dashboard of equal-sized counters gives no indication which evidence needs review.

**Check in your project · 项目验收**　Reassign a synthetic exception and verify the evidence trail remains attached to the same case.

**Study prompt · 用户验证**　For chain-of-custody cases distinguish ownership from resolution. Ask whether the twelve units were recovered.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/enterprise/palantir.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1005) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

---

[← McKinsey](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey) · [Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise)
