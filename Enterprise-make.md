**Manufacturing order · 制造单排程与生产**

What changes when production has no components to consume? · 无待消耗组件时生产动作有何变化？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Manufacturing Execution Systems (MES) · 制造执行系统

**Role · 岗位**　Production planner · 生产计划员　　**Design language · 设计语言**　Order header · 单据状态栏

<a name="pair"></a>

**Same action · 同一步操作**　Review production without components · 核对无组件生产

<a name="pair-make"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-en.png" width="49%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux-en.png" width="49%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-en.png" width="100%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux-en.png" width="100%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-make)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Place the order and planned output above the components. Show the production decision below. · 先展示制造单与计划产量，再展示组件，最后放置生产确认动作。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Provide a direct return to materials before continuing. · 继续之前可以直接回到组件核对。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#make` · Manufacturing order · 制造单排程与生产

**Try it · 试一试**　Return to components and verify that production has not been confirmed. Retry without components and acknowledge the warning. · 返回组件核对，确认尚未完工。重新选择无组件并确认提示。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Link the production prompt back to components before continuing without them. A scheduling change alone cannot establish completed output.

无组件提示可返回核对，改排程不代表完工。

- **Plan · 排程**　Name the missing prerequisite for scheduling. · 排程不可用时提示缺少的前提。

- **Produce · 生产确认**　Offer a way back to component review before proceeding. · 在确认前提供返回核对组件的入口。

- **Batch · 批量完工**　Preview excluded orders before running a batch. · 执行前列出将被排除的制造单及原因。

## See also · 参见

[Production feedback · 生产报工审核](https://github.com/Billy775326/frontend-md/wiki/Enterprise-mes)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-11-18](https://github.com/odoo/odoo/commit/a490dbddf5938560d48e6725cfd2148597dd8378) · [Reference · 项目参考](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/demo.js)
