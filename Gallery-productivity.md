[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Productivity & SaaS · 生产力与 SaaS

<a name="examples"></a>

[Arc](#user-content-example-arc) · [Basecamp](#user-content-example-basecamp) · [Cal.com](#user-content-example-cal) · [Gamma](#user-content-example-gamma) · [GitBook](#user-content-example-gitbook) · [Intercom](#user-content-example-intercom) · [Linear](#user-content-example-linear-app) · [Loom](#user-content-example-loom) · [Mintlify](#user-content-example-mintlify) · [monday.com](#user-content-example-monday) · [Notion](#user-content-example-notion) · [Resend](#user-content-example-resend) · [SAP](#user-content-example-sap) · [Slack](#user-content-example-slack) · [Todoist](#user-content-example-todoist) · [Zapier](#user-content-example-zapier)

<details>
<summary>All 16 walkthroughs · 按任务打开完整案例（16）</summary>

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

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-arc"></a>

## Arc · 产品迁移公告

**Publish a product transition letter**　·　`Jump to June` → `June 30`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png" width="49%" align="top" alt="Arc · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png" width="49%" align="top" alt="Arc · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png" width="100%" align="top" alt="Arc · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png" width="100%" align="top" alt="Arc · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-arc)

</details>

Turn the migration paragraph into a small export checklist. Keep its progress visible while moving between notice and deadline. 把迁移步骤放在信件时间线里，切到截止日期时保留导出路径。

<details>
<summary>Try both pages · 试一试　Jump to June</summary>

A subscriber reading a closure notice needs to find a deadline and leave with a usable export plan.

署名信配时间轴，迁移入口紧邻生效日期，窄屏可直接定位。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Reader resources**，按 Esc 返回，核对操作结果是否保留。

跳到六月生效日，展开导出步骤，回到四月重读通知。

`Jump to June` → `Show export steps` → `Close steps` → `Back to April`

**UX.md**　`Show export steps` → `1 · Open Settings`　·　Undo / 返回　`Close steps`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L1)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-arc) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/arc/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-basecamp"></a>

## Basecamp · 项目进度汇报

**Collect project check-ins**　·　`Reply to May 1` → `May 1 · Answered`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png" width="49%" align="top" alt="Basecamp · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png" width="49%" align="top" alt="Basecamp · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png" width="100%" align="top" alt="Basecamp · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png" width="100%" align="top" alt="Basecamp · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-basecamp)

</details>

Keep one reply draft per check-in date. Answering the previous question must leave this week’s question and unfinished response intact. 按日期隔离每周问答，补答上期后本周仍是未答，草稿可以接着写。

<details>
<summary>Try both pages · 试一试　Reply to May 1</summary>

A teammate answering an overdue check-in needs to keep this week’s response private.

彩纸式分组按日期归档，黄色标记待答问题，补答旧问题不影响本期。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Team updates**，按 Esc 返回，核对操作结果是否保留。

先写本期草稿，再补答五月一日，撤销旧回复，核对五月八日草稿。

`Draft May 8 reply` → `Reply to May 1` → `Undo reply`

**UX.md**　`Draft May 8 reply` → `May 8 draft`　·　Undo / 返回　`Hide May 8 draft`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L14)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L16)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-basecamp) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/basecamp/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-cal"></a>

## Cal.com · 会议时段预约

**Reserve a meeting slot**　·　`Tokyo` → `May 06`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png" width="49%" align="top" alt="Cal.com · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png" width="49%" align="top" alt="Cal.com · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png" width="100%" align="top" alt="Cal.com · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png" width="100%" align="top" alt="Cal.com · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-cal)

</details>

Review the same appointment in both cities together. Mark the date rollover explicitly so changing display zones cannot reschedule the meeting. 把两地日期并排复核，标明东京已是次日，切换时区不改预约时刻。

<details>
<summary>Try both pages · 试一试　Tokyo</summary>

A coordinator in London scheduling with Tokyo needs to communicate the correct date across midnight.

白底时段旁显示时区，跨日切换后确认页保留同一时刻。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Invitation**，按 Esc 返回，核对操作结果是否保留。

切换东京，核对两个日期，再回伦敦确认预约时刻没有改变。

`Tokyo` → `Check both dates` → `London`

**UX.md**　`Check both dates` → `Next day · 07:30`　·　Undo / 返回　`Single timezone`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L27)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L27)

[13. Localization](https://github.com/Billy775326/frontend-md/blob/main/UX.md#13-localization)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-cal) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/cal/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-gamma"></a>

## Gamma · 演示内容编排

**Reorder presentation sections**　·　`Move section up` → `02 · Market`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png" width="49%" align="top" alt="Gamma · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png" width="49%" align="top" alt="Gamma · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png" width="100%" align="top" alt="Gamma · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png" width="100%" align="top" alt="Gamma · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-gamma)

</details>

Show the selected page’s outline address outside the gradient preview. Recompute the parent section number after a move and keep the page order. 在预览上方标明选中页路径，章节移动后只更新父级编号，子页次序保持。

<details>
<summary>Try both pages · 试一试　Move section up</summary>

A presenter moving a section needs its Timeline slide to remain second inside that section.

渐变章节配大纲和预览，键盘整体移动章节时保留子页顺序。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Speaker notes**，按 Esc 返回，核对操作结果是否保留。

先定位时间线，再上移整章并还原，观察章序改变而页序不变。

`Locate Timeline` → `Move section up` → `Move section down`

**UX.md**　`Locate Timeline` → `02 / Launch / 02`　·　Undo / 返回　`Hide location`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L39)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L50)

[14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-gamma) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gamma/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-gitbook"></a>

## GitBook · 版本化文档查阅

**Navigate versioned documentation**　·　`Version 1` → `Unavailable in v1`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png" width="49%" align="top" alt="GitBook · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png" width="49%" align="top" alt="GitBook · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png" width="100%" align="top" alt="GitBook · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png" width="100%" align="top" alt="GitBook · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-gitbook)

</details>

Open the nearest shared parent when a version lacks the topic. Keep the requested path so returning to v2 can recover the example. 旧版缺页时查看最近的共有父级，返回新版仍定位到原章节。

<details>
<summary>Try both pages · 试一试　Version 1</summary>

A maintainer reading older documentation needs a valid ancestor when the selected topic is missing.

白色阅读区固定版本，旧版缺少章节时说明并返回最近父级。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Related guides**，按 Esc 返回，核对操作结果是否保留。

切到旧版，打开导入概览，回到主题并恢复新版，核对原路径。

`Version 1` → `Open Imports overview` → `Return to topic` → `Return to v2`

**UX.md**　`Open Imports overview` → `Imports overview · v2`　·　Undo / 返回　`Return to topic`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L51)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L61)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gitbook/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-intercom"></a>

## Intercom · 客服会话转接

**Hand a case to support**　·　`Cancel transfer` → `Transfer canceled`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png" width="49%" align="top" alt="Intercom · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png" width="49%" align="top" alt="Intercom · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png" width="100%" align="top" alt="Intercom · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png" width="100%" align="top" alt="Intercom · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-intercom)

</details>

Isolate the customer view from the internal handoff. Render only the current unsent customer reply and restore both drafts on return. 切到客户可见预览时只显示对外回复，内部联系摘要留在原处，返回后分别恢复。

<details>
<summary>Try both pages · 试一试　Cancel transfer</summary>

A support agent reconsidering a handoff must keep the private summary separate from the customer reply.

暖白对话区旁预览接收方与转交摘要，取消时分别保留内外草稿。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Case details**，按 Esc 返回，核对操作结果是否保留。

取消转交，预览客户会看到的内容，再回到转交界面核对草稿。

`Cancel transfer` → `Preview customer message` → `Back to handoff` → `Review transfer`

**UX.md**　`Preview customer message` → `Customer preview`　·　Undo / 返回　`Back to handoff`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L65)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L79)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-intercom) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/intercom/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-linear-app"></a>

## Linear · 连续审阅监测计划

**Review successive monitoring plans**　·　`Mobile support answers` → `#3 · Complete`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png" width="49%" align="top" alt="Linear · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png" width="49%" align="top" alt="Linear · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png" width="100%" align="top" alt="Linear · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png" width="100%" align="top" alt="Linear · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-linear-app)

</details>

Move between the two selected plans without leaving the split view. Recalculate remaining questions from the active result and retain the mobile scope. 在常驻详情中核对剩余问题，切换任务时更新对应计划和题数，保留移动端范围。

<details>
<summary>Try both pages · 试一试　Mobile support answers</summary>

Review the two mobile plans with the arrow keys. Mark a plan reviewed, filter to running tasks and reverse the review.

让审阅人始终知道正在读哪条计划、还剩哪条没审。批次“运行完成”和人工“已经审阅”是两件独立的事。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Plan settings**，按 Esc 返回，核对操作结果是否保留。

切换到 Atlas，标记已审，再只看运行中。核对计划、问题与按钮同步切到 Orion。恢复全部后只撤销 Atlas 的审阅。

**UX.md**　`Inspect question plan` → `Orion · 8 pending`　·　Undo / 返回　`Hide plan`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/linear.app.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/linear.app.js#L1)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/linear.app/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-loom"></a>

## Loom · 录屏时间点评论

**Comment on a recording**　·　`Seek to 01:10` → `Player · 01:10`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png" width="49%" align="top" alt="Loom · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png" width="49%" align="top" alt="Loom · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png" width="100%" align="top" alt="Loom · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png" width="100%" align="top" alt="Loom · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-loom)

</details>

Let reviewers return from a seek to the original comment time. Leave the editable comment pinned to its creation instant. 时间戳可直接定位评论起点，拖动播放器后返回原时间继续输入。

<details>
<summary>Try both pages · 试一试　Seek to 01:10</summary>

A teammate writing a comment wants to inspect a later frame without moving the original annotation.

蓝色操作贴近视频，评论绑定起草时刻，拖动进度后时间锚点不漂移。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Chapters**，按 Esc 返回，核对操作结果是否保留。

固定十六秒评论，跳到一分十秒，再回到评论时刻。

`Pin comment time` → `Seek to 01:10` → `Return to comment`

**UX.md**　`Pin comment time` → `Pinned · 00:16`　·　Undo / 返回　`Unpin time`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L80)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L97)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-loom) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/loom/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mintlify"></a>

## Mintlify · 接口文档试用

**Try an API example**　·　`Python` → `client.list`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png" width="49%" align="top" alt="Mintlify · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png" width="49%" align="top" alt="Mintlify · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png" width="100%" align="top" alt="Mintlify · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png" width="100%" align="top" alt="Mintlify · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mintlify)

</details>

Keep the request limit outside the language switch. Update the displayed parameter and active language snippet from the same value. 文档参数与代码示例共用同一数值，切换编程语言时保留已选条数。

<details>
<summary>Try both pages · 试一试　Python</summary>

An integrator porting a request to Python needs the same result limit in both snippets.

密集文档并列参数与示例，切换语言时保留已填参数。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request fields**，按 Esc 返回，核对操作结果是否保留。

限制为十条，切到 Python，回 JavaScript，核对参数后恢复默认。

`Limit to 10` → `Python` → `JavaScript` → `Restore 25`

**UX.md**　`Limit to 10` → `10 documents`　·　Undo / 返回　`Restore 25`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L95)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L108)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-mintlify) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/mintlify/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-monday"></a>

## monday.com · 工作状态快速更新

**Update work status inline**　·　`Mark ready` → `Preview · Ready`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png" width="49%" align="top" alt="monday.com · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png" width="49%" align="top" alt="monday.com · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png" width="100%" align="top" alt="monday.com · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png" width="100%" align="top" alt="monday.com · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-monday)

</details>

Rehearse a failed status save only on Preview. Restore that cell and keep the other owner and status untouched, then allow retry. 模拟单行保存失败，恢复原状态并保留重试，另一行无需回滚。

<details>
<summary>Try both pages · 试一试　Mark ready</summary>

A project lead needs to distinguish a locally chosen status from a confirmed update.

多色状态格直接切换并显示文字，保存失败只还原对应行。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release notes**，按 Esc 返回，核对操作结果是否保留。

标记就绪，模拟保存失败，重回编辑，检查另一行状态未变化。

`Mark ready` → `Simulate save failure` → `Retry editing`

**UX.md**　`Simulate save failure` → `Preview unchanged`　·　Undo / 返回　`Retry editing`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L106)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L119)

[03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-monday) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/monday/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-notion"></a>

## Notion · 共享文档大纲整理

**Organize a shared outline**　·　`Indent launch` → `Nested under planning`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png" width="49%" align="top" alt="Notion · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png" width="49%" align="top" alt="Notion · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png" width="100%" align="top" alt="Notion · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png" width="100%" align="top" alt="Notion · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-notion)

</details>

Preview the entire subtree before changing indentation. Show the resulting path and keep both child blocks in their original order on undo. 缩进前预览整棵子树，改变层级时保留两个子块，撤销后回原位置。

<details>
<summary>Try both pages · 试一试　Indent launch</summary>

A document owner nesting a launch plan needs to move its children as one subtree.

文档块聚焦后显示操作，移动时预览层级，撤销保留整棵子树。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Document outline**，按 Esc 返回，核对操作结果是否保留。

先预览层级，缩进发布计划，再撤销，核对子项顺序。

`Preview hierarchy` → `Indent launch` → `Undo indent`

**UX.md**　`Preview hierarchy` → `Planning / Launch`　·　Undo / 返回　`Close hierarchy`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L120)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L145)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-notion) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/notion/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-resend"></a>

## Resend · 邮件投递追踪

**Trace an email delivery**　·　`Retry failed recipient` → `Attempt 2 queued`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png" width="49%" align="top" alt="Resend · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png" width="49%" align="top" alt="Resend · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png" width="100%" align="top" alt="Resend · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png" width="100%" align="top" alt="Resend · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-resend)

</details>

Preview the retry envelope using the message ID. Remove delivered addresses and distinguish a queued attempt from a confirmed delivery. 按邮件编号预览实际重发名单，剔除已成功收件人，排队后仍待确认。

<details>
<summary>Try both pages · 试一试　Retry failed recipient</summary>

A sender must retry a failed address without sending a duplicate to the successful recipient.

深色事件流按邮件标识归组，重发前仅列失败收件人。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

先预览重试名单，再重试失败地址，重放后核对成功地址的次数。

`Preview retry list` → `Retry failed recipient` → `Replay delivery`

**UX.md**　`Preview retry list` → `1 eligible · b@example.org`　·　Undo / 返回　`Close list`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L133)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L160)

[09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-resend) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/resend/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-sap"></a>

## SAP · 采购审批

**Approve a purchase request**　·　`Review request` → `Outside your limit`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png" width="49%" align="top" alt="SAP · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png" width="49%" align="top" alt="SAP · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png" width="100%" align="top" alt="SAP · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png" width="100%" align="top" alt="SAP · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-sap)

</details>

Show the approval gap on the request before opening review. Route the exception to finance and keep requester and amount together. 打开审批前先算出超额部分，列明申请方和财务转交路径，超限不允许直接批准。

<details>
<summary>Try both pages · 试一试　Review request</summary>

A delegated approver needs to determine the authority gap before routing a purchase.

灰白审批区集中申请人、金额和例外，超出权限时解释限制。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

进入申请，计算超出额度的部分，返回队列前说明由谁处理。

`Review request` → `Check approval gap` → `Close calculation` → `Return to queue`

**UX.md**　`Check approval gap` → `$1,620 over limit`　·　Undo / 返回　`Close calculation`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L150)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L179)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-sap) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/sap/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-slack"></a>

## Slack · 频道内回复讨论串

**Reply inside a channel thread**　·　`Sprint notes` → `Thread 2`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png" width="49%" align="top" alt="Slack · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png" width="49%" align="top" alt="Slack · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png" width="100%" align="top" alt="Slack · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png" width="100%" align="top" alt="Slack · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-slack)

</details>

Preview channel sharing for one thread only. Keep each recipient and draft separate, and require a fresh decision after a thread switch. 只预览当前讨论串转到频道的内容，切换时关闭预览，分别保留给 Evan 和 Mina 的草稿。

<details>
<summary>Try both pages · 试一试　Sprint notes</summary>

A contributor drafting two replies must know whether a message will reach the thread or the entire channel.

深紫区标明频道，回复框紧贴原消息，切换讨论串分别保留草稿，转发到频道需明确选择。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Channel details**，按 Esc 返回，核对操作结果是否保留。

预览第一条的频道分享，换到冲刺讨论，核对收件人，再回到发布计划。

`Preview channel share` → `Sprint notes` → `Launch plan` → `Preview channel share`

**UX.md**　`Preview channel share` → `Evan → #product`　·　Undo / 返回　`Cancel preview`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L170)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L194)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-slack) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/slack/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-todoist"></a>

## Todoist · 快速记录待办

**Capture a task quickly**　·　`Remove date` → `No due date`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png" width="49%" align="top" alt="Todoist · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png" width="49%" align="top" alt="Todoist · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png" width="100%" align="top" alt="Todoist · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png" width="100%" align="top" alt="Todoist · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-todoist)

</details>

Review the exact typed title and inferred date as separate values. Removing the suggestion should leave the word Friday in the original text. 把识别到的日期与标题分开复核，移除提醒不会删掉标题里的星期五。

<details>
<summary>Try both pages · 试一试　Remove date</summary>

A writer uses Friday in the title of a recurring report without intending to set a due date.

暖白底单一红色入口优先记录标题，移除识别出的日期不破坏原文。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Task details**，按 Esc 返回，核对操作结果是否保留。

去掉自动日期，预览任务，恢复建议后核对标题中的 Friday 没有丢。

`Remove date` → `Preview task` → `Edit task` → `Restore suggestion`

**UX.md**　`Preview task` → `Due · Friday`　·　Undo / 返回　`Edit task`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L182)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L219)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-todoist) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/todoist/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-zapier"></a>

## Zapier · 自动化步骤验证

**Test an automation step**　·　`Change source field` → `Retest required`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png" width="49%" align="top" alt="Zapier · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png" width="49%" align="top" alt="Zapier · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png" width="100%" align="top" alt="Zapier · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png" width="100%" align="top" alt="Zapier · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-zapier)

</details>

Follow the source field through the mapping before notifying. Mark stale downstream steps and suspend notification until the new mapping passes. 沿来源字段查看受影响步骤，改字段后旧测试失效，通知等待重测。

<details>
<summary>Try both pages · 试一试　Change source field</summary>

An automation owner changes an input field and needs to know which downstream checks are stale.

暖色步骤区展示输入、映射与结果，上游修改后标出待重测的下游步骤。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Workflow settings**，按 Esc 返回，核对操作结果是否保留。

显示依赖，替换来源字段，找出暂停步骤，恢复测试过的映射。

`Trace dependencies` → `Change source field` → `Restore tested mapping`

**UX.md**　`Trace dependencies` → `Email → Map`　·　Undo / 返回　`Hide dependency path`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L192)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L237)

[10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-zapier) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/zapier/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
