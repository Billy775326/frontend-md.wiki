**Linear · 连续审阅监测计划**

**Review successive monitoring plans**　Move between the two selected plans without leaving the split view. Recalculate remaining questions from the active result and retain the mobile scope. 在常驻详情中核对剩余问题，切换任务时更新对应计划和题数，保留移动端范围。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　审阅客服计划，再只查还在执行的工作。现在回去撤销那次审阅，哪条计划仍在运行？

<a name="example-linear-app"></a>

**Same action · 同一步操作**　`Mobile support answers` → `#3 · Complete`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png" width="49%" align="top" alt="Linear · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png" width="49%" align="top" alt="Linear · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png" width="100%" align="top" alt="Linear · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png" width="100%" align="top" alt="Linear · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-linear-app)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Monitoring tasks**
>
> Review mobile monitoring plans without leaving the task queue.

**Base example · 基础示例**　`Mobile support answers` → `#3 · Complete`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Linear
Workspace　 /　 Mobile
Plan settings
Monitoring tasks
Running only
Mobile · 2 results
0 of 2 reviewed
Mobile search visibility
Orion　 ·　 Running
Mobile support answers
Atlas　 ·　 Complete
#3 · Complete
Back to tasks
Mobile support answers
North / Atlas　 ·　 09:21 UTC
8 / 8 questions
Sampling plan
Help coverage for mobile accounts
How do I recover a saved draft?
Mark reviewed
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/linear.app/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/linear.app-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/linear.app.js#L1)

**Visual reference · 视觉参考**　The [Linear visual reference](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/linear.app/DESIGN.md) describes dark surfaces, thin dividers and restrained lavender emphasis. The reference covers marketing pages. The split view and its keyboard behavior are decisions for this example.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　让审阅人始终知道正在读哪条计划、还剩哪条没审。批次“运行完成”和人工“已经审阅”是两件独立的事。

**Same action · 同一步操作**　`Mobile support answers` → `#3 · Complete`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Linear
Workspace　 /　 Mobile
Plan settings
Monitoring tasks
Running only
Mobile · 2 results
0 of 2 reviewed
Mobile search visibility
Orion　 ·　 Running
Mobile support answers
Atlas　 ·　 Complete
↑ ↓　Select a task
#3 · Complete
Back to tasks
Mobile support answers
North / Atlas　 ·　 09:21 UTC
8 / 8 questions
Sampling plan
Help coverage for mobile accounts
How do I recover a saved draft?
Mark reviewed
Inspect question plan
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/linear.app/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/linear.app-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/linear.app.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　Review the two mobile plans with the arrow keys. Mark a plan reviewed, filter to running tasks and reverse the review.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#linear.app`

Reset before each trial. Keep the steps within a trial together. Open **Plan settings** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Plan settings**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切换到 Atlas，标记已审，再只看运行中。核对计划、问题与按钮同步切到 Orion。恢复全部后只撤销 Atlas 的审阅。

**Separate trial · 重置后另试**

**UX.md**　`Inspect question plan` → `Orion · 8 pending`　·　Undo / 返回　`Hide plan`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Linear
Workspace　 /　 Mobile
Plan settings
Monitoring tasks
Running only
Mobile · 2 results
0 of 2 reviewed
Mobile search visibility
Orion　 ·　 Running
Mobile support answers
Atlas　 ·　 Complete
↑ ↓　Select a task
#2 · Running
Back to tasks
Mobile search visibility
Cedar / Orion　 ·　 09:36 UTC
4 / 12 questions
Sampling plan
Discoverability across product searches
Where can I find the mobile release notes?
Orion · 8 pending
Mark reviewed
Hide plan
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Selection and detail · 选中与详情](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/inspector.md)　Let the selected dark row own a single reading pane. At phone width open that plan in sequence and return to its row. For comparing totals, switch to a grid.

详情归属选中行，窄屏逐条阅读并原位返回。跨行比总量改用表格。

Keep the selected plan beside a compact task list.

**Trade-off · 取舍**　A wide comparison grid would reduce the room for reading a plan. For side-by-side run comparisons, choose the table profile instead. A dark theme alone does not justify a split view.

**Check in your project · 项目验收**　Move between two tasks without dismissing a layer. Filter the current task away and verify that the previous plan and its actions disappear. Repeat at narrow width and confirm focus returns.

**Reference and proposed test · 参考依据与验证提案**　[Linear Inbox](https://linear.app/docs/inbox)　Inbox actions can target one selected notification. A monitoring plan adds a different decision. Finish a run in the background while the reviewer reads it. The human review marker must remain unchanged.

后台执行结束时，人工审阅标记仍应保持原状。

**Study prompt · 用户验证**　Ask someone to review support, inspect active work, then correct the prior decision. Record wrong-record actions, unintentional focus transfers and whether they can name the remaining task without reopening the queue.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Intercom](https://github.com/Billy775326/frontend-md/wiki/Example-intercom) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-linear-app) · [Loom →](https://github.com/Billy775326/frontend-md/wiki/Example-loom)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/linear.app.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L533) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-linear-app)
