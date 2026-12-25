**Arc · 产品迁移公告**

**Publish a product transition letter**　Turn the migration paragraph into a small export checklist. Keep its progress visible while moving between notice and deadline. 把迁移步骤放在信件时间线里，切到截止日期时保留导出路径。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　读完迁移通知后，请告诉朋友最晚什么时候行动，以及从哪里开始导出资料。

<a name="example-arc"></a>

**Same action · 同一步操作**　`Jump to June` → `June 30`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png" width="49%" align="top" alt="Arc · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png" width="49%" align="top" alt="Arc · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png" width="100%" align="top" alt="Arc · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png" width="100%" align="top" alt="Arc · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-arc)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **A letter to our readers**
>
> A guide to taking your reading list with you when the service closes.

**Base example · 基础示例**　`Jump to June` → `June 30`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Our old reading room is closing. Your saved pages can travel with you.
April · Notice
Back to April
June 30 · Migration deadline
Export your list from Settings → Library before the archive closes.
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/arc/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/arc-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L1)

**Visual reference · 视觉参考**　A signature band and scalloped transition introduce a serif letter and timeline.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　署名信配时间轴，迁移入口紧邻生效日期，窄屏可直接定位。

**Same action · 同一步操作**　`Jump to June` → `June 30`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
April notice
June 30
Migration
Our old reading room is closing. Your saved pages can travel with you.
April · Notice
Back to April
June 30 · Migration deadline
Export your list from Settings → Library before the archive closes.
Show export steps
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/arc/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/arc-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A subscriber reading a closure notice needs to find a deadline and leave with a usable export plan.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#arc`

Reset before each trial. Keep the steps within a trial together. Open **Reader resources** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Reader resources**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　跳到六月生效日，展开导出步骤，回到四月重读通知。

`Jump to June` → `Show export steps` → `Close steps` → `Back to April`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Show export steps` → `1 · Open Settings`　·　Undo / 返回　`Close steps`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Our old reading room is closing. Your saved pages can travel with you.
April · Notice
Jump to June
April 8 · Service announcement
Close steps
1 · Open Settings
2 · Choose Library
3 · Export saved pages
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Place migration directly on the dated milestone below the signed letter. An expired route should lead to current instructions with its old date intact.

迁移入口紧邻生效时间，过期指引保留日期并转向现行说明。

Place dated milestones in the reading path and a migration link beside the relevant deadline.

**Trade-off · 取舍**　A feature carousel would obscure the effective date.

**Check in your project · 项目验收**　Jump to a milestone on mobile and locate the next action without rereading the introduction.

**Study prompt · 用户验证**　In a service migration separate the notice date from cutover. Ask when access ends and where export starts.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-arc) · [Basecamp →](https://github.com/Billy775326/frontend-md/wiki/Example-basecamp)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/arc.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L485) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-arc)
