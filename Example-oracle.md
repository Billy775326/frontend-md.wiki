**Oracle · 采购单据核对**

**Reconcile purchase records**　Restrict reconciliation to rows with unequal quantities. Show the outstanding unit count beside each exception before inspecting its receipt. 只列出数量不一致的货品，带上差额再核对收货单，退出后恢复原清单。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　账单数量能否由收货凭证支持？请指出有争议的物品、数量和对应凭证。

<a name="example-oracle"></a>

**Same action · 同一步操作**　`Inspect mismatch` → `Receipt R-12`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png" width="49%" align="top" alt="Oracle · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png" width="49%" align="top" alt="Oracle · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png" width="100%" align="top" alt="Oracle · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png" width="100%" align="top" alt="Oracle · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-oracle)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Purchase reconciliation**
>
> Compare the quantities on an order, a delivery and an invoice.

**Base example · 基础示例**　`Inspect mismatch` → `Receipt R-12`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Item | Ordered | Received | Billed
Cable | 16 | 12 | 16
Stand | 3 | 3 | 3
Close receipt
Receipt R-12
12 cables received · 4 outstanding
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/oracle/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/oracle-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L133)

**Visual reference · 视觉参考**　A ladder of warm grays separates nested records with minimal chromatic distraction.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖灰分层并排核对订单、收货与发票，展开差异仍保留原值。

**Same action · 同一步操作**　`Inspect mismatch` → `Receipt R-12`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Only exceptions
Item | Ordered | Received | Billed
Cable | 16 | 12 | 16
Stand | 3 | 3 | 3
Cables received
12 / 16
ordered and billed
Close receipt
Receipt R-12
12 cables received · 4 outstanding
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/oracle/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/oracle-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L159)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An accounts clerk wants to reconcile a cable invoice with the quantity actually received.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#oracle`

Reset before each trial. Keep the steps within a trial together. Open **Source documents** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Source documents**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　只看例外，查看收货凭证，再关闭凭证核对缺口是否仍有四件。

`Only exceptions` → `Inspect mismatch` → `Close receipt`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L99)

**Separate trial · 重置后另试**

**UX.md**　`Only exceptions` → `4 cables outstanding`　·　Undo / 返回　`All items`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
All items
4 cables outstanding
Item | Ordered | Received | Billed
Cable | 16 | 12 | 16
Inspect mismatch
One quantity mismatch
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Align source values by purchase line across the warm panels. One invoice spanning several receipts needs a receipt breakdown before showing a variance.

三单按采购行对齐，多次收货先展开构成再判差异。

Align order, receipt and invoice values. Expand a mismatch in place with its source document.

**Trade-off · 取舍**　Separate tabs force operators to memorize amounts.

**Check in your project · 项目验收**　Expand a quantity mismatch and verify all three source values stay visible.

**Study prompt · 用户验证**　For returns compare item units before summing exceptions. Have the clerk cite the receipt and the quantity requiring review.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Netlify](https://github.com/Billy775326/frontend-md/wiki/Example-netlify) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-oracle) · [PlanetScale →](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/oracle.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L421) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-oracle)
