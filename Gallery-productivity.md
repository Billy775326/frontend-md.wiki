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

Both versions use the same visual reference and fictional records. Select an image for its full size.

两版使用同一视觉参考和虚构数据。完整流程样板在同一步截图，其余示例展示入口与专属操作结果。点图查看原图。

## Arc · 产品迁移公告

**Publish a product transition letter**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/arc/UX.md)

署名信配时间轴，迁移入口紧邻生效日期，窄屏可直接定位。

Turn the migration paragraph into a small export checklist. Keep its progress visible while moving between notice and deadline.

**Base example · 基础示例**　`Jump to June` → `June 30`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/arc-design.png)

**UX.md**　`Show export steps` → `1 · Open Settings`　·　Undo / 返回　`Close steps`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/arc-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Arc · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png) | [![Arc · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Jump to June</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Reader resources**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-arc) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L1) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Basecamp · 项目进度汇报

**Collect project check-ins**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/basecamp/UX.md)

彩纸式分组按日期归档，黄色标记待答问题，补答旧问题不影响本期。

Keep one reply draft per check-in date. Answering the previous question must leave this week’s question and unfinished response intact.

**Base example · 基础示例**　`Reply to May 1` → `May 1 · Answered`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/basecamp-design.png)

**UX.md**　`Draft May 8 reply` → `May 8 draft`　·　Undo / 返回　`Hide May 8 draft`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/basecamp-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Basecamp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png) | [![Basecamp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Reply to May 1</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Team updates**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L16)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-basecamp) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L14) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Cal.com · 会议时段预约

**Reserve a meeting slot**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/cal/UX.md)

白底时段旁显示时区，跨日切换后确认页保留同一时刻。

Review the same appointment in both cities together. Mark the date rollover explicitly so changing display zones cannot reschedule the meeting.

**Base example · 基础示例**　`Tokyo` → `May 06`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cal-design.png)

**UX.md**　`Check both dates` → `Next day · 07:30`　·　Undo / 返回　`Single timezone`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cal-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Cal.com · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png) | [![Cal.com · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Tokyo</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Invitation**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L27)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-cal) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L27) · [13. Localization](https://github.com/Billy775326/frontend-md/blob/main/UX.md#13-localization) · [↑ Index · 目录](#user-content-examples)

## Gamma · 演示内容编排

**Reorder presentation sections**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gamma/UX.md)

渐变章节配大纲和预览，键盘整体移动章节时保留子页顺序。

Show the selected page’s outline address outside the gradient preview. Recompute the parent section number after a move and keep the page order.

**Base example · 基础示例**　`Move section up` → `02 · Market`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gamma-design.png)

**UX.md**　`Locate Timeline` → `02 / Launch / 02`　·　Undo / 返回　`Hide location`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gamma-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Gamma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png) | [![Gamma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Move section up</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Speaker notes**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L50)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-gamma) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L39) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

## GitBook · 版本化文档查阅

**Navigate versioned documentation**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gitbook/UX.md)

白色阅读区固定版本，旧版缺少章节时说明并返回最近父级。

Open the nearest shared parent when a version lacks the topic. Keep the requested path so returning to v2 can recover the example.

**Base example · 基础示例**　`Version 1` → `Unavailable in v1`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitbook-design.png)

**UX.md**　`Open Imports overview` → `Imports overview · v2`　·　Undo / 返回　`Return to topic`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitbook-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![GitBook · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png) | [![GitBook · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Version 1</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Related guides**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L61)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L51) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Intercom · 客服会话转接

**Hand a case to support**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/intercom/UX.md)

暖白对话区旁预览接收方与转交摘要，取消时分别保留内外草稿。

Isolate the customer view from the internal handoff. Render only the current unsent customer reply and restore both drafts on return.

**Base example · 基础示例**　`Cancel transfer` → `Transfer canceled`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design.png)

**UX.md**　`Preview customer message` → `Customer preview`　·　Undo / 返回　`Back to handoff`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/intercom-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Intercom · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design.png) | [![Intercom · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/intercom-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Cancel transfer</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Case details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L79)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-intercom) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L65) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Linear · 连续审阅监测计划

**Review successive monitoring plans**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/linear.app/UX.md)

深灰列表配常驻详情，连续审阅时切换选中项，过滤后同步更新计划。

**Journey · 完整流程**　Review the two mobile plans with the arrow keys. Mark a plan reviewed, filter to running tasks and reverse the review. 用方向键连续审阅两个移动端计划。标记已审、只看运行中，再撤销审阅。

**体验目标**　让审阅人始终知道正在读哪条计划、还剩哪条没审。批次“运行完成”和人工“已经审阅”是两件独立的事。

Both images show the result of **Mobile support answers**. 两版在同一步截图，下方另列可尝试的专属操作。

Move between the two selected plans without leaving the split view. Recalculate remaining questions from the active result and retain the mobile scope.

**Base example · 基础示例**　`Mobile support answers` → `#3 · Complete`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/linear.app-design.png)

**UX.md**　`Inspect question plan` → `Orion · 8 pending`　·　Undo / 返回　`Hide plan`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/linear.app-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Linear · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png) | [![Linear · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Mobile support answers</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Plan settings**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/linear.app.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/linear.app.js#L1) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Loom · 录屏时间点评论

**Comment on a recording**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/loom/UX.md)

蓝色操作贴近视频，评论绑定起草时刻，拖动进度后时间锚点不漂移。

Let reviewers return from a seek to the original comment time. Leave the editable comment pinned to its creation instant.

**Base example · 基础示例**　`Seek to 01:10` → `Player · 01:10`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/loom-design.png)

**UX.md**　`Pin comment time` → `Pinned · 00:16`　·　Undo / 返回　`Unpin time`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/loom-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Loom · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design.png) | [![Loom · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/loom-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Seek to 01:10</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Chapters**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L97)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-loom) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L80) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Mintlify · 接口文档试用

**Try an API example**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/mintlify/UX.md)

密集文档并列参数与示例，切换语言时保留已填参数。

Keep the request limit outside the language switch. Update the displayed parameter and active language snippet from the same value.

**Base example · 基础示例**　`Python` → `client.list`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mintlify-design.png)

**UX.md**　`Limit to 10` → `10 documents`　·　Undo / 返回　`Restore 25`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mintlify-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Mintlify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png) | [![Mintlify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Python</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Request fields**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L108)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mintlify) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L95) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## monday.com · 工作状态快速更新

**Update work status inline**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/monday/UX.md)

多色状态格直接切换并显示文字，保存失败只还原对应行。

Rehearse a failed status save only on Preview. Restore that cell and keep the other owner and status untouched, then allow retry.

**Base example · 基础示例**　`Mark ready` → `Preview · Ready`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/monday-design.png)

**UX.md**　`Simulate save failure` → `Preview unchanged`　·　Undo / 返回　`Retry editing`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/monday-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![monday.com · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png) | [![monday.com · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Mark ready</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Release notes**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L119)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-monday) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L106) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Notion · 共享文档大纲整理

**Organize a shared outline**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/notion/UX.md)

文档块聚焦后显示操作，移动时预览层级，撤销保留整棵子树。

Preview the entire subtree before changing indentation. Show the resulting path and keep both child blocks in their original order on undo.

**Base example · 基础示例**　`Indent launch` → `Nested under planning`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/notion-design.png)

**UX.md**　`Preview hierarchy` → `Planning / Launch`　·　Undo / 返回　`Close hierarchy`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/notion-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Notion · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design.png) | [![Notion · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/notion-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Indent launch</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Document outline**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L145)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-notion) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L120) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Resend · 邮件投递追踪

**Trace an email delivery**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/resend/UX.md)

深色事件流按邮件标识归组，重发前仅列失败收件人。

Preview the retry envelope using the message ID. Remove delivered addresses and distinguish a queued attempt from a confirmed delivery.

**Base example · 基础示例**　`Retry failed recipient` → `Attempt 2 queued`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/resend-design.png)

**UX.md**　`Preview retry list` → `1 eligible · b@example.org`　·　Undo / 返回　`Close list`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/resend-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Resend · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png) | [![Resend · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Retry failed recipient</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L160)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-resend) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L133) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [↑ Index · 目录](#user-content-examples)

## SAP · 采购审批

**Approve a purchase request**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/sap/UX.md)

灰白审批区集中申请人、金额和例外，超出权限时解释限制。

Show the approval gap on the request before opening review. Route the exception to finance and keep requester and amount together.

**Base example · 基础示例**　`Review request` → `Outside your limit`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sap-design.png)

**UX.md**　`Check approval gap` → `$1,620 over limit`　·　Undo / 返回　`Close calculation`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sap-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![SAP · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png) | [![SAP · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Review request</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Request details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L179)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-sap) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L150) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Slack · 频道内回复讨论串

**Reply inside a channel thread**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/slack/UX.md)

深紫区标明频道，回复框紧贴原消息，切换讨论串分别保留草稿，转发到频道需明确选择。

Preview channel sharing for one thread only. Keep each recipient and draft separate, and require a fresh decision after a thread switch.

**Base example · 基础示例**　`Sprint notes` → `Thread 2`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/slack-design.png)

**UX.md**　`Preview channel share` → `Evan → #product`　·　Undo / 返回　`Cancel preview`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/slack-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Slack · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png) | [![Slack · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Sprint notes</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Channel details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L194)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-slack) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L170) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Todoist · 快速记录待办

**Capture a task quickly**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/todoist/UX.md)

暖白底单一红色入口优先记录标题，移除识别出的日期不破坏原文。

Review the exact typed title and inferred date as separate values. Removing the suggestion should leave the word Friday in the original text.

**Base example · 基础示例**　`Remove date` → `No due date`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/todoist-design.png)

**UX.md**　`Preview task` → `Due · Friday`　·　Undo / 返回　`Edit task`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/todoist-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Todoist · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png) | [![Todoist · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Remove date</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Task details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L219)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-todoist) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L182) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Zapier · 自动化步骤验证

**Test an automation step**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/zapier/UX.md)

暖色步骤区展示输入、映射与结果，上游修改后标出待重测的下游步骤。

Follow the source field through the mapping before notifying. Mark stale downstream steps and suspend notification until the new mapping passes.

**Base example · 基础示例**　`Change source field` → `Retest required`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/zapier-design.png)

**UX.md**　`Trace dependencies` → `Email → Map`　·　Undo / 返回　`Hide dependency path`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/zapier-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Zapier · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png) | [![Zapier · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Change source field</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Workflow settings**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L237)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-zapier) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L192) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
