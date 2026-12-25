**IBM · 跨行比较监测批次**

**Compare monitoring runs**　Keep task names as the row entry and compare planned versus remaining work by model. Leave editing out of running rows. 用任务名进入详情，在表格原位切换剩余题数。运行中不放编辑和删除入口。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　哪批采样还没结束？试着给已经完成的任务换个名字，先不要保存。返回时你还在看哪批任务？

<a name="example-ibm"></a>

**Same action · 同一步操作**　`Search visibility` → `Task #2`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design.png" width="49%" align="top" alt="IBM · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design-ux.png" width="49%" align="top" alt="IBM · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design.png" width="100%" align="top" alt="IBM · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design-ux.png" width="100%" align="top" alt="IBM · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ibm)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Monitoring tasks**
>
> Compare the latest mobile checks and inspect a running batch.

**Base example · 基础示例**　`Search visibility` → `Task #2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
IBM
Field Lab　 /　 Operations
Monitoring plan
Workspace　 /　 Monitoring　 /　 Mobile
Monitoring tasks
Mobile　 ·　 2 of 2 tasks
Task | Provider / Model | Latest batch | Last run · UTC
Search visibility | Cedar / Orion | 4 / 12 · Running | 09:36 UTC
Support answers | North / Atlas | 8 / 8 · Complete | 09:21 UTC
Task #2　 /　 Search visibility
Close detail
Cedar / Orion　 ·　 09:36 UTC
4 / 12　 Running
Sampling plan　 /　 Mobile
Discoverability across product searches
Editing locked while this batch is running.
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ibm/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ibm-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/ibm.js#L1)

**Visual reference · 视觉参考**　The [IBM visual reference](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ibm/DESIGN.md) describes flat tiers, a blue accent, square controls and gray dividers. Its Known Gaps section explicitly leaves out product data tables. The following behavior is our proposal. Use the host application's table, layer and focus conventions.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　不用逐个进入详情就能判断进度。维护动作只作用于已核对的任务，取消后仍然回到原来的筛选结果。

**Same action · 同一步操作**　`Search visibility` → `Task #2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
IBM
Field Lab　 /　 Operations
Monitoring plan
Workspace　 /　 Monitoring　 /　 Mobile
Monitoring tasks
Mobile　 ·　 2 of 2 tasks
Show remaining questions
Task | Provider / Model | Latest batch | Last run · UTC
Search visibility | Cedar / Orion | 4 / 12 · Running | 09:36 UTC
Support answers | North / Atlas | 8 / 8 · Complete | 09:21 UTC
Task #2　 /　 Search visibility
Close detail
Cedar / Orion　 ·　 09:36 UTC
4 / 12　 Running
8 questions remaining
Sampling plan　 /　 Mobile
Discoverability across product searches
Where can I find the mobile release notes?
Editing locked while this batch is running.
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/ibm/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ibm-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/ibm.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　Compare both batches, filter to Atlas, open the completed task and cancel a rename. Clear the filter and inspect the running task.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ibm`

Reset before each trial. Keep the steps within a trial together. Open **Monitoring plan** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Monitoring plan**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先比较剩余题数，再筛选 Atlas。打开已完成的任务，清空名称触发校验，取消并返回。核对原名、查询条件和焦点，再验证运行中任务没有改名按钮。

**Separate trial · 重置后另试**

**UX.md**　`Show remaining questions` → `8 left`　·　Undo / 返回　`Show progress`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
IBM
Field Lab　 /　 Operations
Monitoring plan
Workspace　 /　 Monitoring　 /　 Mobile
Monitoring tasks
Mobile　 ·　 2 of 2 tasks
Show progress
Task | Provider / Model | Remaining | Last run · UTC
Search visibility | Cedar / Orion | 8 left · Running | 09:36 UTC
Support answers | North / Atlas | 0 left · Complete | 09:21 UTC
Select a task name to review its sampling plan.
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Keep batch progress in aligned cells and filters above the grid. Only add a workspace toggle when operators switch modules. It belongs to navigation, outside the action column.

批次进度留在对齐列。只有跨模块工作台才需要侧栏开关，开关归导航标题行。

Use the task name as the single route to its result.

**Trade-off · 取舍**　Repeated row menus would cost space without helping this comparison task. If operators routinely edit across rows, test a direct row action against this placement. Measure time and mistakes for both comparison and maintenance.

**Check in your project · 项目验收**　Compare two counts without opening detail, then inspect one task, cancel a rename and return to the same name. In the active list, each row has exactly one interactive target for this single-model fixture.

**Reference and proposed test · 参考依据与验证提案**　[Carbon left panel](https://www.carbondesignsystem.com/building-blocks/core/components/ui-shell-left-panel/guidelines)　Carbon distinguishes product navigation from a global header. Our comparison page has no module switch. For a larger product, try the [separate navigation exercise](https://github.com/Billy775326/frontend-md/wiki/Workspace-navigation) with a filter and note intact.

表格里无需放工作区开关。跨模块时另验收导航，切换前后核对筛选和备注。

**Study prompt · 用户验证**　Ask an operator which run needs attention, then ask them to check a proposed name without saving. Record unnecessary detail visits, wrong-record attempts, any lost filter and the final ID. A quick completion with the wrong record is a failure.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← HP](https://github.com/Billy775326/frontend-md/wiki/Example-hp) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-ibm) · [NVIDIA →](https://github.com/Billy775326/frontend-md/wiki/Example-nvidia)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/ibm.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L885) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-ibm)
