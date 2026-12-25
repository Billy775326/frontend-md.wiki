**Palantir · 运营异常研判**

**Investigate an operations exception**　Prepare an evidence summary tied to the case number. Update the handoff owner independently of the two original scan events. 转交时用案例号绑定两次扫描与差额，只变更责任人，保留原证据。

[Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　把库存差异交给运营。接手的人要查哪两条证据？移交是否意味着数量已对上？

<a name="example-palantir"></a>

**Same action · 同一步操作**　`Assign to operations` → `Owner · Operations`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png" width="49%" align="top" alt="Palantir · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png" width="49%" align="top" alt="Palantir · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png" width="100%" align="top" alt="Palantir · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png" width="100%" align="top" alt="Palantir · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-palantir)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/palantir/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/palantir-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L33)

**Visual reference · 视觉参考**　Declarative editorial headings and compact demonstration links make a clear assertion prominent.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　标题直述异常，证据链接到时间线，转交后保留原案例与依据。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/palantir/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/palantir-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L26)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An intake analyst needs to transfer an inventory discrepancy with its evidence attached.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#palantir`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Link the anomaly heading to a timestamped event. A handoff across access boundaries must preserve the case ID without exposing restricted evidence.

异常定位到事件，跨权限转交保留案件号并隐藏受限证据。

Lead with a concise exception statement and link its evidence to a timeline. Show ownership before reassignment.

**Trade-off · 取舍**　A dashboard of equal-sized counters gives no indication which evidence needs review.

**Check in your project · 项目验收**　Reassign a synthetic exception and verify the evidence trail remains attached to the same case.

**Study prompt · 用户验证**　For chain-of-custody cases distinguish ownership from resolution. Ask whether the twelve units were recovered.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← McKinsey](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey) · [Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise#user-content-example-palantir)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/enterprise/palantir.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1005) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

[↑ Compare · 返回对照图](#user-content-example-palantir)
