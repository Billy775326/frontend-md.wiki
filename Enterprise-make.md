[Gallery · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [Index · 查找案例](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

[MES](https://github.com/Billy775326/frontend-md/wiki/Gallery-workflow-MES) / Production planner · 生产计划员

# MES / Manufacturing order · 制造单排程与生产

> What changes when production has no components to consume? · 无待消耗组件时生产动作有何变化？

**Role · 岗位**　Production planner · 生产计划员　　**Design language · 设计语言**　Order header · 单据状态栏

**Same action · 同一步操作**　Review production without components · 核对无组件生产

<a name="pair"></a>

<a name="pair-make"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design.png" width="49%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux.png" width="49%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design.png" width="100%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/make/design-ux.png" width="100%" align="top" alt="Manufacturing order · 制造单排程与生产 · DESIGN.md + UX.md"></picture>

[↑ Back · 回到缩略图](#user-content-pair-make)

</details>

**DESIGN.md**　Place the order and planned output above the components. Show the production decision below. · 先展示制造单与计划产量，再展示组件，最后放置生产确认动作。

**DESIGN.md + UX.md**　Provide a direct return to materials before continuing. · 继续之前可以直接回到组件核对。

**Try it · 试一试**　Return to components and verify that production has not been confirmed. Retry without components and acknowledge the warning. · 返回组件核对，确认尚未完工。重新选择无组件并确认提示。

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#make` · Manufacturing order · 制造单排程与生产

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/make/demo.js)

## Reference project · 参考项目

[Odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-11-18](https://github.com/odoo/odoo/commit/a490dbddf5938560d48e6725cfd2148597dd8378) · [Reference · 项目参考](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db)

**More in MES · 同类案例**　[Production feedback · 生产报工审核](https://github.com/Billy775326/frontend-md/wiki/Enterprise-mes)
