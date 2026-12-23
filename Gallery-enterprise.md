[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Enterprise & Consulting · 企业与咨询

<a name="examples"></a>

<details>
<summary>Browse 3 examples · 按任务选择示例（3）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Deloitte](https://github.com/Billy775326/frontend-md/wiki/Example-deloitte) | Find an industry specialist · 行业顾问匹配 |
| [McKinsey](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey) | Inspect a research exhibit · 研究图表核验 |
| [Palantir](https://github.com/Billy775326/frontend-md/wiki/Example-palantir) | Investigate an operations exception · 运营异常研判 |

</details>

Tie decisions to the supporting record. Keep ownership, routing and evidence available through review.

让决策可回查原始记录，交接前后都能核对负责人和依据。

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## Deloitte · 行业顾问匹配

**Find an industry specialist**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/deloitte/UX.md)

**User journey · 用户旅程**　An energy client wants to route an inquiry to the right regional team without re-entering the service.

**体验目标**　深色导航逐层选择行业与地区，咨询表沿用已选服务，返回保留筛选。

Both images show the result of **Start inquiry**. 两版在同一步截图，其他操作见下方试走路径。

Carry the selected service path into the inquiry. Let the visitor reopen the routing summary without clearing the topic draft.

**Base example · 基础示例**　`Start inquiry` → `Inquiry draft`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deloitte-design.png)

**Same action · 同一步操作**　`Start inquiry` → `Inquiry draft`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deloitte-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Deloitte · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png) | [![Deloitte · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Start inquiry</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Engagement**，按 Esc 返回，核对操作结果是否保留。

确认路由，开始咨询，返回匹配页复核行业、地区和服务。

`Check routing` → `Start inquiry` → `Back to matches`

**UX.md**　`Check routing` → `Energy → North`　·　Undo / 返回　`Close routing`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-deloitte) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L1) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## McKinsey · 研究图表核验

**Inspect a research exhibit**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/mckinsey/UX.md)

**User journey · 用户旅程**　An executive needs to verify a percentage in a quarterly report against the sample size.

**体验目标**　轻量大标题引入报告，编号图表就近展示口径与来源，返回时保留时期。

Both images show the result of **View exhibit data**. 两版在同一步截图，其他操作见下方试走路径。

Pair the numbered exhibit with its sample base. Convert shares to counts without detaching the data from the quarter and report.

**Base example · 基础示例**　`View exhibit data` → `Survey responses`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mckinsey-design.png)

**Same action · 同一步操作**　`View exhibit data` → `Survey responses`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mckinsey-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![McKinsey · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design.png) | [![McKinsey · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design-ux.png) |

<details>
<summary>Try both pages · 试一试　View exhibit data</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Methodology**，按 Esc 返回，核对操作结果是否保留。

显示团队数，打开图表数据，回到图表检查报告季度。

`Show team counts` → `View exhibit data` → `Return to chart`

**UX.md**　`Show team counts` → `48 hybrid teams`　·　Undo / 返回　`Hide counts`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L11)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L17) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Palantir · 运营异常研判

**Investigate an operations exception**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/palantir/UX.md)

**User journey · 用户旅程**　An intake analyst needs to transfer an inventory discrepancy with its evidence attached.

**体验目标**　标题直述异常，证据链接到时间线，转交后保留原案例与依据。

Both images show the result of **Assign to operations**. 两版在同一步截图，其他操作见下方试走路径。

Prepare an evidence summary tied to the case number. Update the handoff owner independently of the two original scan events.

**Base example · 基础示例**　`Assign to operations` → `Owner · Operations`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/palantir-design.png)

**Same action · 同一步操作**　`Assign to operations` → `Owner · Operations`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/palantir-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Palantir · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design.png) | [![Palantir · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/palantir-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Assign to operations</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Shipment**，按 Esc 返回，核对操作结果是否保留。

准备交接，分派给运营，再退回受理，检查案例编号和差额。

`Prepare handoff` → `Assign to operations` → `Return to intake`

**UX.md**　`Prepare handoff` → `80 − 68 = 12`　·　Undo / 返回　`Close summary`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L26)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-palantir) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L33) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
