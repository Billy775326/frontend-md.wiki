[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise)

# Palantir · 运营异常研判

**Investigate an operations exception**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/palantir-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/palantir/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L26)

[![Palantir · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#palantir`

Choose a version and reset before each action. Open **Shipment** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Shipment**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Lead with a concise exception statement and link its evidence to a timeline. Show ownership before reassignment.

标题直述异常，证据链接到时间线，转交后保留原案例与依据。

**Trade-off · 取舍**　A dashboard of equal-sized counters gives no indication which evidence needs review.

**Check in your project · 项目验收**　Reassign a synthetic exception and verify the evidence trail remains attached to the same case.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/enterprise/palantir.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1005) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

---

[← McKinsey](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey) · [Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise)
