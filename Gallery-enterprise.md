[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Enterprise & Consulting · 企业与咨询

<a name="examples"></a>

[Deloitte](#user-content-example-deloitte) · [McKinsey](#user-content-example-mckinsey) · [Palantir](#user-content-example-palantir)

<details>
<summary>All 3 walkthroughs · 按任务打开完整案例（3）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Deloitte](https://github.com/Billy775326/frontend-md/wiki/Example-deloitte) | Find an industry specialist · 行业顾问匹配 |
| [McKinsey](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey) | Inspect a research exhibit · 研究图表核验 |
| [Palantir](https://github.com/Billy775326/frontend-md/wiki/Example-palantir) | Investigate an operations exception · 运营异常研判 |

</details>

Tie decisions to the supporting record. Keep ownership, routing and evidence available through review.

让决策可回查原始记录，交接前后都能核对负责人和依据。

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-deloitte"></a>

## Deloitte · 行业顾问匹配

**Find an industry specialist**　·　`Start inquiry` → `Inquiry draft`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png" width="49%" align="top" alt="Deloitte · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png" width="49%" align="top" alt="Deloitte · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png" width="100%" align="top" alt="Deloitte · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png" width="100%" align="top" alt="Deloitte · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-deloitte)

</details>

Carry the selected service path into the inquiry. Let the visitor reopen the routing summary without clearing the topic draft. 咨询草稿中可回看行业、地区和服务的分派路径，不覆盖已填主题。

<details>
<summary>Try both pages · 试一试　Start inquiry</summary>

An energy client wants to route an inquiry to the right regional team without re-entering the service.

深色导航逐层选择行业与地区，咨询表沿用已选服务，返回保留筛选。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Engagement**，按 Esc 返回，核对操作结果是否保留。

确认路由，开始咨询，返回匹配页复核行业、地区和服务。

`Check routing` → `Start inquiry` → `Back to matches`

**UX.md**　`Check routing` → `Energy → North`　·　Undo / 返回　`Close routing`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L1)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-deloitte) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/deloitte/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mckinsey"></a>

## McKinsey · 研究图表核验

**Inspect a research exhibit**　·　`View exhibit data` → `Survey responses`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design.png" width="49%" align="top" alt="McKinsey · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design-ux.png" width="49%" align="top" alt="McKinsey · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design.png" width="100%" align="top" alt="McKinsey · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design-ux.png" width="100%" align="top" alt="McKinsey · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mckinsey)

</details>

Pair the numbered exhibit with its sample base. Convert shares to counts without detaching the data from the quarter and report. 在第 03 号图表旁按同一季度换算团队数，保留分母与调查口径。

<details>
<summary>Try both pages · 试一试　View exhibit data</summary>

An executive needs to verify a percentage in a quarterly report against the sample size.

轻量大标题引入报告，编号图表就近展示口径与来源，返回时保留时期。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Methodology**，按 Esc 返回，核对操作结果是否保留。

显示团队数，打开图表数据，回到图表检查报告季度。

`Show team counts` → `View exhibit data` → `Return to chart`

**UX.md**　`Show team counts` → `48 hybrid teams`　·　Undo / 返回　`Hide counts`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L17)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L11)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/mckinsey/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-palantir"></a>

## Palantir · 运营异常研判

**Investigate an operations exception**　·　`Assign to operations` → `Owner · Operations`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png" width="49%" align="top" alt="Palantir · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png" width="49%" align="top" alt="Palantir · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png" width="100%" align="top" alt="Palantir · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png" width="100%" align="top" alt="Palantir · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-palantir)

</details>

Prepare an evidence summary tied to the case number. Update the handoff owner independently of the two original scan events. 转交时用案例号绑定两次扫描与差额，只变更责任人，保留原证据。

<details>
<summary>Try both pages · 试一试　Assign to operations</summary>

An intake analyst needs to transfer an inventory discrepancy with its evidence attached.

标题直述异常，证据链接到时间线，转交后保留原案例与依据。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Shipment**，按 Esc 返回，核对操作结果是否保留。

准备交接，分派给运营，再退回受理，检查案例编号和差额。

`Prepare handoff` → `Assign to operations` → `Return to intake`

**UX.md**　`Prepare handoff` → `80 − 68 = 12`　·　Undo / 返回　`Close summary`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L33)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L26)

[01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-palantir) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/palantir/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
