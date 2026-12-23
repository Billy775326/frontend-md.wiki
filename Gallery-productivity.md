[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Productivity & SaaS · 生产力与 SaaS

<a name="examples"></a>

<details>
<summary>Browse 16 examples · 按任务选择示例（16）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Arc](https://github.com/Billy775326/frontend-md/wiki/Example-arc) | Publish a product transition letter · 产品迁移公告 |
| [Basecamp](https://github.com/Billy775326/frontend-md/wiki/Example-basecamp) | Collect project check-ins · 项目进度汇报 |
| [Cal.com](https://github.com/Billy775326/frontend-md/wiki/Example-cal) | Reserve a meeting slot · 会议时段预约 |
| [Gamma](https://github.com/Billy775326/frontend-md/wiki/Example-gamma) | Reorder presentation sections · 演示内容编排 |
| [GitBook](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook) | Navigate versioned documentation · 版本化文档查阅 |
| [Intercom](https://github.com/Billy775326/frontend-md/wiki/Example-intercom) | Hand a case to support · 客服会话转接 |
| [Linear](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app) | Review successive monitoring plans · 连续审阅监测计划 |
| [Loom](https://github.com/Billy775326/frontend-md/wiki/Example-loom) | Comment on a recording · 录屏时间点评论 |
| [Mintlify](https://github.com/Billy775326/frontend-md/wiki/Example-mintlify) | Try an API example · 接口文档试用 |
| [monday.com](https://github.com/Billy775326/frontend-md/wiki/Example-monday) | Update work status inline · 工作状态快速更新 |
| [Notion](https://github.com/Billy775326/frontend-md/wiki/Example-notion) | Organize a shared outline · 共享文档大纲整理 |
| [Resend](https://github.com/Billy775326/frontend-md/wiki/Example-resend) | Trace an email delivery · 邮件投递追踪 |
| [SAP](https://github.com/Billy775326/frontend-md/wiki/Example-sap) | Approve a purchase request · 采购审批 |
| [Slack](https://github.com/Billy775326/frontend-md/wiki/Example-slack) | Reply inside a channel thread · 频道内回复讨论串 |
| [Todoist](https://github.com/Billy775326/frontend-md/wiki/Example-todoist) | Capture a task quickly · 快速记录待办 |
| [Zapier](https://github.com/Billy775326/frontend-md/wiki/Example-zapier) | Test an automation step · 自动化步骤验证 |

</details>

Follow the working object across views. Keep drafts with the right person, thread or record and scope undo to the last change.

视图变化时保留工作对象，按收件人、讨论串或记录隔离草稿，撤销只影响目标操作。

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## Arc · 产品迁移公告

**Publish a product transition letter**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/arc/UX.md)

**User journey · 用户旅程**　A subscriber reading a closure notice needs to find a deadline and leave with a usable export plan.

**体验目标**　署名信配时间轴，迁移入口紧邻生效日期，窄屏可直接定位。

Both images show the result of **Jump to June**. 两版在同一步截图，其他操作见下方试走路径。

Turn the migration paragraph into a small export checklist. Keep its progress visible while moving between notice and deadline.

**Base example · 基础示例**　`Jump to June` → `June 30`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/arc-design.png)

**Same action · 同一步操作**　`Jump to June` → `June 30`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/arc-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Arc · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png) | [![Arc · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Jump to June</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Reader resources**，按 Esc 返回，核对操作结果是否保留。

跳到六月生效日，展开导出步骤，回到四月重读通知。

`Jump to June` → `Show export steps` → `Close steps` → `Back to April`

**UX.md**　`Show export steps` → `1 · Open Settings`　·　Undo / 返回　`Close steps`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-arc) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L1) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Basecamp · 项目进度汇报

**Collect project check-ins**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/basecamp/UX.md)

**User journey · 用户旅程**　A teammate answering an overdue check-in needs to keep this week’s response private.

**体验目标**　彩纸式分组按日期归档，黄色标记待答问题，补答旧问题不影响本期。

Both images show the result of **Reply to May 1**. 两版在同一步截图，其他操作见下方试走路径。

Keep one reply draft per check-in date. Answering the previous question must leave this week’s question and unfinished response intact.

**Base example · 基础示例**　`Reply to May 1` → `May 1 · Answered`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/basecamp-design.png)

**Same action · 同一步操作**　`Reply to May 1` → `May 1 · Answered`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/basecamp-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Basecamp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png) | [![Basecamp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Reply to May 1</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Team updates**，按 Esc 返回，核对操作结果是否保留。

先写本期草稿，再补答五月一日，撤销旧回复，核对五月八日草稿。

`Draft May 8 reply` → `Reply to May 1` → `Undo reply`

**UX.md**　`Draft May 8 reply` → `May 8 draft`　·　Undo / 返回　`Hide May 8 draft`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L16)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-basecamp) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L14) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Cal.com · 会议时段预约

**Reserve a meeting slot**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/cal/UX.md)

**User journey · 用户旅程**　A coordinator in London scheduling with Tokyo needs to communicate the correct date across midnight.

**体验目标**　白底时段旁显示时区，跨日切换后确认页保留同一时刻。

Both images show the result of **Tokyo**. 两版在同一步截图，其他操作见下方试走路径。

Review the same appointment in both cities together. Mark the date rollover explicitly so changing display zones cannot reschedule the meeting.

**Base example · 基础示例**　`Tokyo` → `May 06`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cal-design.png)

**Same action · 同一步操作**　`Tokyo` → `May 06`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cal-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Cal.com · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png) | [![Cal.com · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Tokyo</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Invitation**，按 Esc 返回，核对操作结果是否保留。

切换东京，核对两个日期，再回伦敦确认预约时刻没有改变。

`Tokyo` → `Check both dates` → `London`

**UX.md**　`Check both dates` → `Next day · 07:30`　·　Undo / 返回　`Single timezone`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L27)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-cal) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L27) · [13. Localization](https://github.com/Billy775326/frontend-md/blob/main/UX.md#13-localization) · [↑ Index · 目录](#user-content-examples)

## Gamma · 演示内容编排

**Reorder presentation sections**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gamma/UX.md)

**User journey · 用户旅程**　A presenter moving a section needs its Timeline slide to remain second inside that section.

**体验目标**　渐变章节配大纲和预览，键盘整体移动章节时保留子页顺序。

Both images show the result of **Move section up**. 两版在同一步截图，其他操作见下方试走路径。

Show the selected page’s outline address outside the gradient preview. Recompute the parent section number after a move and keep the page order.

**Base example · 基础示例**　`Move section up` → `02 · Market`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gamma-design.png)

**Same action · 同一步操作**　`Move section up` → `02 · Market`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gamma-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Gamma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png) | [![Gamma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Move section up</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Speaker notes**，按 Esc 返回，核对操作结果是否保留。

先定位时间线，再上移整章并还原，观察章序改变而页序不变。

`Locate Timeline` → `Move section up` → `Move section down`

**UX.md**　`Locate Timeline` → `02 / Launch / 02`　·　Undo / 返回　`Hide location`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L50)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-gamma) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L39) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

## GitBook · 版本化文档查阅

**Navigate versioned documentation**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gitbook/UX.md)

**User journey · 用户旅程**　A maintainer reading older documentation needs a valid ancestor when the selected topic is missing.

**体验目标**　白色阅读区固定版本，旧版缺少章节时说明并返回最近父级。

Both images show the result of **Version 1**. 两版在同一步截图，其他操作见下方试走路径。

Open the nearest shared parent when a version lacks the topic. Keep the requested path so returning to v2 can recover the example.

**Base example · 基础示例**　`Version 1` → `Unavailable in v1`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitbook-design.png)

**Same action · 同一步操作**　`Version 1` → `Unavailable in v1`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitbook-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![GitBook · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png) | [![GitBook · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Version 1</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Related guides**，按 Esc 返回，核对操作结果是否保留。

切到旧版，打开导入概览，回到主题并恢复新版，核对原路径。

`Version 1` → `Open Imports overview` → `Return to topic` → `Return to v2`

**UX.md**　`Open Imports overview` → `Imports overview · v2`　·　Undo / 返回　`Return to topic`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L61)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L51) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Intercom · 客服会话转接

**Hand a case to support**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/intercom/UX.md)

**User journey · 用户旅程**　A support agent reconsidering a handoff must keep the private summary separate from the customer reply.

**体验目标**　暖白对话区旁预览接收方与转交摘要，取消时分别保留内外草稿。

Both images show the result of **Cancel transfer**. 两版在同一步截图，其他操作见下方试走路径。

Isolate the customer view from the internal handoff. Render only the current unsent customer reply and restore both drafts on return.

**Base example · 基础示例**　`Cancel transfer` → `Transfer canceled`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design.png)

**Same action · 同一步操作**　`Cancel transfer` → `Transfer canceled`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Intercom · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png) | [![Intercom · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Cancel transfer</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Case details**，按 Esc 返回，核对操作结果是否保留。

取消转交，预览客户会看到的内容，再回到转交界面核对草稿。

`Cancel transfer` → `Preview customer message` → `Back to handoff` → `Review transfer`

**UX.md**　`Preview customer message` → `Customer preview`　·　Undo / 返回　`Back to handoff`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L79)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-intercom) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L65) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Linear · 连续审阅监测计划

**Review successive monitoring plans**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/linear.app/UX.md)

**User journey · 用户旅程**　Review the two mobile plans with the arrow keys. Mark a plan reviewed, filter to running tasks and reverse the review.

**体验目标**　让审阅人始终知道正在读哪条计划、还剩哪条没审。批次“运行完成”和人工“已经审阅”是两件独立的事。

Both images show the result of **Mobile support answers**. 两版在同一步截图，其他操作见下方试走路径。

Move between the two selected plans without leaving the split view. Recalculate remaining questions from the active result and retain the mobile scope.

**Base example · 基础示例**　`Mobile support answers` → `#3 · Complete`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/linear.app-design.png)

**Same action · 同一步操作**　`Mobile support answers` → `#3 · Complete`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/linear.app-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Linear · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png) | [![Linear · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Mobile support answers</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Plan settings**，按 Esc 返回，核对操作结果是否保留。

切换到 Atlas，标记已审，再只看运行中。核对计划、问题与按钮同步切到 Orion。恢复全部后只撤销 Atlas 的审阅。

Review the two mobile plans with the arrow keys. Mark a plan reviewed, filter to running tasks and reverse the review.

**UX.md**　`Inspect question plan` → `Orion · 8 pending`　·　Undo / 返回　`Hide plan`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/linear.app.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/linear.app.js#L1) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Loom · 录屏时间点评论

**Comment on a recording**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/loom/UX.md)

**User journey · 用户旅程**　A teammate writing a comment wants to inspect a later frame without moving the original annotation.

**体验目标**　蓝色操作贴近视频，评论绑定起草时刻，拖动进度后时间锚点不漂移。

Both images show the result of **Seek to 01:10**. 两版在同一步截图，其他操作见下方试走路径。

Let reviewers return from a seek to the original comment time. Leave the editable comment pinned to its creation instant.

**Base example · 基础示例**　`Seek to 01:10` → `Player · 01:10`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/loom-design.png)

**Same action · 同一步操作**　`Seek to 01:10` → `Player · 01:10`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/loom-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Loom · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png) | [![Loom · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Seek to 01:10</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Chapters**，按 Esc 返回，核对操作结果是否保留。

固定十六秒评论，跳到一分十秒，再回到评论时刻。

`Pin comment time` → `Seek to 01:10` → `Return to comment`

**UX.md**　`Pin comment time` → `Pinned · 00:16`　·　Undo / 返回　`Unpin time`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L97)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-loom) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L80) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Mintlify · 接口文档试用

**Try an API example**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/mintlify/UX.md)

**User journey · 用户旅程**　An integrator porting a request to Python needs the same result limit in both snippets.

**体验目标**　密集文档并列参数与示例，切换语言时保留已填参数。

Both images show the result of **Python**. 两版在同一步截图，其他操作见下方试走路径。

Keep the request limit outside the language switch. Update the displayed parameter and active language snippet from the same value.

**Base example · 基础示例**　`Python` → `client.list`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mintlify-design.png)

**Same action · 同一步操作**　`Python` → `client.list`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mintlify-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Mintlify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png) | [![Mintlify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Python</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request fields**，按 Esc 返回，核对操作结果是否保留。

限制为十条，切到 Python，回 JavaScript，核对参数后恢复默认。

`Limit to 10` → `Python` → `JavaScript` → `Restore 25`

**UX.md**　`Limit to 10` → `10 documents`　·　Undo / 返回　`Restore 25`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L108)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mintlify) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L95) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## monday.com · 工作状态快速更新

**Update work status inline**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/monday/UX.md)

**User journey · 用户旅程**　A project lead needs to distinguish a locally chosen status from a confirmed update.

**体验目标**　多色状态格直接切换并显示文字，保存失败只还原对应行。

Both images show the result of **Mark ready**. 两版在同一步截图，其他操作见下方试走路径。

Rehearse a failed status save only on Preview. Restore that cell and keep the other owner and status untouched, then allow retry.

**Base example · 基础示例**　`Mark ready` → `Preview · Ready`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/monday-design.png)

**Same action · 同一步操作**　`Mark ready` → `Preview · Ready`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/monday-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![monday.com · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png) | [![monday.com · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Mark ready</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release notes**，按 Esc 返回，核对操作结果是否保留。

标记就绪，模拟保存失败，重回编辑，检查另一行状态未变化。

`Mark ready` → `Simulate save failure` → `Retry editing`

**UX.md**　`Simulate save failure` → `Preview unchanged`　·　Undo / 返回　`Retry editing`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L119)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-monday) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L106) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Notion · 共享文档大纲整理

**Organize a shared outline**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/notion/UX.md)

**User journey · 用户旅程**　A document owner nesting a launch plan needs to move its children as one subtree.

**体验目标**　文档块聚焦后显示操作，移动时预览层级，撤销保留整棵子树。

Both images show the result of **Indent launch**. 两版在同一步截图，其他操作见下方试走路径。

Preview the entire subtree before changing indentation. Show the resulting path and keep both child blocks in their original order on undo.

**Base example · 基础示例**　`Indent launch` → `Nested under planning`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/notion-design.png)

**Same action · 同一步操作**　`Indent launch` → `Nested under planning`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/notion-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Notion · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png) | [![Notion · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Indent launch</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Document outline**，按 Esc 返回，核对操作结果是否保留。

先预览层级，缩进发布计划，再撤销，核对子项顺序。

`Preview hierarchy` → `Indent launch` → `Undo indent`

**UX.md**　`Preview hierarchy` → `Planning / Launch`　·　Undo / 返回　`Close hierarchy`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L145)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-notion) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L120) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Resend · 邮件投递追踪

**Trace an email delivery**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/resend/UX.md)

**User journey · 用户旅程**　A sender must retry a failed address without sending a duplicate to the successful recipient.

**体验目标**　深色事件流按邮件标识归组，重发前仅列失败收件人。

Both images show the result of **Retry failed recipient**. 两版在同一步截图，其他操作见下方试走路径。

Preview the retry envelope using the message ID. Remove delivered addresses and distinguish a queued attempt from a confirmed delivery.

**Base example · 基础示例**　`Retry failed recipient` → `Attempt 2 queued`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/resend-design.png)

**Same action · 同一步操作**　`Retry failed recipient` → `Attempt 2 queued`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/resend-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Resend · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png) | [![Resend · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Retry failed recipient</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

先预览重试名单，再重试失败地址，重放后核对成功地址的次数。

`Preview retry list` → `Retry failed recipient` → `Replay delivery`

**UX.md**　`Preview retry list` → `1 eligible · b@example.org`　·　Undo / 返回　`Close list`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L160)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-resend) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L133) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [↑ Index · 目录](#user-content-examples)

## SAP · 采购审批

**Approve a purchase request**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/sap/UX.md)

**User journey · 用户旅程**　A delegated approver needs to determine the authority gap before routing a purchase.

**体验目标**　灰白审批区集中申请人、金额和例外，超出权限时解释限制。

Both images show the result of **Review request**. 两版在同一步截图，其他操作见下方试走路径。

Show the approval gap on the request before opening review. Route the exception to finance and keep requester and amount together.

**Base example · 基础示例**　`Review request` → `Outside your limit`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sap-design.png)

**Same action · 同一步操作**　`Review request` → `Outside your limit`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sap-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![SAP · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png) | [![SAP · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Review request</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

进入申请，计算超出额度的部分，返回队列前说明由谁处理。

`Review request` → `Check approval gap` → `Close calculation` → `Return to queue`

**UX.md**　`Check approval gap` → `$1,620 over limit`　·　Undo / 返回　`Close calculation`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L179)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-sap) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L150) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Slack · 频道内回复讨论串

**Reply inside a channel thread**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/slack/UX.md)

**User journey · 用户旅程**　A contributor drafting two replies must know whether a message will reach the thread or the entire channel.

**体验目标**　深紫区标明频道，回复框紧贴原消息，切换讨论串分别保留草稿，转发到频道需明确选择。

Both images show the result of **Sprint notes**. 两版在同一步截图，其他操作见下方试走路径。

Preview channel sharing for one thread only. Keep each recipient and draft separate, and require a fresh decision after a thread switch.

**Base example · 基础示例**　`Sprint notes` → `Thread 2`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/slack-design.png)

**Same action · 同一步操作**　`Sprint notes` → `Thread 2`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/slack-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Slack · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png) | [![Slack · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Sprint notes</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Channel details**，按 Esc 返回，核对操作结果是否保留。

预览第一条的频道分享，换到冲刺讨论，核对收件人，再回到发布计划。

`Preview channel share` → `Sprint notes` → `Launch plan` → `Preview channel share`

**UX.md**　`Preview channel share` → `Evan → #product`　·　Undo / 返回　`Cancel preview`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L194)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-slack) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L170) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Todoist · 快速记录待办

**Capture a task quickly**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/todoist/UX.md)

**User journey · 用户旅程**　A writer uses Friday in the title of a recurring report without intending to set a due date.

**体验目标**　暖白底单一红色入口优先记录标题，移除识别出的日期不破坏原文。

Both images show the result of **Remove date**. 两版在同一步截图，其他操作见下方试走路径。

Review the exact typed title and inferred date as separate values. Removing the suggestion should leave the word Friday in the original text.

**Base example · 基础示例**　`Remove date` → `No due date`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/todoist-design.png)

**Same action · 同一步操作**　`Remove date` → `No due date`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/todoist-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Todoist · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png) | [![Todoist · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Remove date</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Task details**，按 Esc 返回，核对操作结果是否保留。

去掉自动日期，预览任务，恢复建议后核对标题中的 Friday 没有丢。

`Remove date` → `Preview task` → `Edit task` → `Restore suggestion`

**UX.md**　`Preview task` → `Due · Friday`　·　Undo / 返回　`Edit task`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L219)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-todoist) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L182) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Zapier · 自动化步骤验证

**Test an automation step**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/zapier/UX.md)

**User journey · 用户旅程**　An automation owner changes an input field and needs to know which downstream checks are stale.

**体验目标**　暖色步骤区展示输入、映射与结果，上游修改后标出待重测的下游步骤。

Both images show the result of **Change source field**. 两版在同一步截图，其他操作见下方试走路径。

Follow the source field through the mapping before notifying. Mark stale downstream steps and suspend notification until the new mapping passes.

**Base example · 基础示例**　`Change source field` → `Retest required`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/zapier-design.png)

**Same action · 同一步操作**　`Change source field` → `Retest required`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/zapier-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Zapier · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png) | [![Zapier · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Change source field</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Workflow settings**，按 Esc 返回，核对操作结果是否保留。

显示依赖，替换来源字段，找出暂停步骤，恢复测试过的映射。

`Trace dependencies` → `Change source field` → `Restore tested mapping`

**UX.md**　`Trace dependencies` → `Email → Map`　·　Undo / 返回　`Hide dependency path`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L237)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-zapier) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L192) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
