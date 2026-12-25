**Replenishment rules · 补货规则**

Can a planner change the suggested order quantity? · 计划员能否改写建议订购量？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Supply Chain Management (SCM) · 供应链管理

**Role · 岗位**　Replenishment planner · 补货计划员　　**Design language · 设计语言**　Editable grid · 可编辑表格

<a name="pair"></a>

**Same action · 同一步操作**　Enable automatic ordering · 开启自动补货

<a name="pair-supply"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-en.png" width="49%" align="top" alt="Replenishment rules · 补货规则 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux-en.png" width="49%" align="top" alt="Replenishment rules · 补货规则 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-en.png" width="100%" align="top" alt="Replenishment rules · 补货规则 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/supply/design-ux-en.png" width="100%" align="top" alt="Replenishment rules · 补货规则 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-supply)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Compare on-hand and forecast stock before the minimum and maximum bands. · 先比较在手与预测库存，再看补货上下限。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Explain the quantity lock and preserve manual input. · 说明数量锁定原因并保留手动值。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#supply` · Replenishment rules · 补货规则

**Try it · 试一试**　Enter 19 manually. Check the automatic result of 30, then switch back to recover 19. · 手动填 19，切到自动核对结果 30，再切回确认手动值仍为 19。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Pair the quantity lock with its replenishment mode. Preserve the manual number during automatic calculation and revalidate it on return.

补货数量锁定说明归属模式，切回手动后复核原值。

- **Forecast · 预测风险**　Keep outstanding receipts visible before ordering. · 下单前就近展示未到货背景。

- **Override · 手动覆盖**　Explain the active rule beside the locked quantity. · 锁定数量时标明当前补货规则。

- **Order · 订购与暂缓**　Make postponement scope explicit before leaving the queue. · 暂缓前说明哪些规则将离开待办。

## See also · 参见

[Purchase order status · 采购计划与入库](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scm)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-08-19](https://github.com/odoo/odoo/commit/5d739f24054bdb894239c21bef0c89820d3c6567) · [Reference · 项目参考](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/supply/demo.js)
