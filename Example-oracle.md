[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Oracle · 采购单据核对

**Reconcile purchase records**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/oracle/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L421) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L133)

## DESIGN.md

**Visual reference · 视觉参考**　A ladder of warm grays separates nested records with minimal chromatic distraction.

The main task comes first. **Source documents** follows below. 主任务在上，相关资料在页面下方。

[![Oracle · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/oracle/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L159)

**UX.md**　`Only exceptions` → `4 cables outstanding`　·　Undo / 返回　`All items`

Restrict reconciliation to rows with unequal quantities. Show the outstanding unit count beside each exception before inspecting its receipt. 只列出数量不一致的货品，带上差额再核对收货单，退出后恢复原清单。

[![Oracle · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#oracle`

`Inspect mismatch` → `Receipt R-12`

Reset the UX version before trying the second image. **UX.md**　`Only exceptions` → `4 cables outstanding`　·　Undo / 返回　`All items`

切换到第二版并重置，再按上面的操作复现右图。打开 **Source documents**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Align order, receipt and invoice values. Expand a mismatch in place with its source document.

暖灰分层并排核对订单、收货与发票，展开差异仍保留原值。

**Trade-off · 取舍**　Separate tabs force operators to memorize amounts.

**Check in your project · 项目验收**　Expand a quantity mismatch and verify all three source values stay visible.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/oracle.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Netlify](https://github.com/Billy775326/frontend-md/wiki/Example-netlify) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [PlanetScale →](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale)
