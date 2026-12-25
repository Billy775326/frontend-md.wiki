**Todoist · 快速记录待办**

**Capture a task quickly**　Review the exact typed title and inferred date as separate values. Removing the suggestion should leave the word Friday in the original text. 把识别到的日期与标题分开复核，移除提醒不会删掉标题里的星期五。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　标题写的是周五简报，但你还没定截止日。怎样保留这几个字并取消日程安排？

<a name="example-todoist"></a>

**Same action · 同一步操作**　`Remove date` → `No due date`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png" width="49%" align="top" alt="Todoist · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png" width="49%" align="top" alt="Todoist · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png" width="100%" align="top" alt="Todoist · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png" width="100%" align="top" alt="Todoist · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-todoist)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Quick capture**
>
> Capture a task and check the suggested date before scheduling it.

**Base example · 基础示例**　`Remove date` → `No due date`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Task title · Write the Friday update
Studio
No due date
Restore suggestion
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/todoist/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/todoist-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L182)

**Visual reference · 视觉参考**　A single tactile red action stands out on warm neutral surfaces and pastel tiles.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖白底单一红色入口优先记录标题，移除识别出的日期不破坏原文。

**Same action · 同一步操作**　`Remove date` → `No due date`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Task title · Write the Friday update
Studio
No due date
Restore suggestion
Preview task
Friday remains in the title. No reminder will be scheduled.
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/todoist/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/todoist-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L219)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A writer uses Friday in the title of a recurring report without intending to set a due date.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#todoist`

Reset before each trial. Keep the steps within a trial together. Open **Task details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Task details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　去掉自动日期，预览任务，恢复建议后核对标题中的 Friday 没有丢。

`Remove date` → `Preview task` → `Edit task` → `Restore suggestion`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L134)

**Separate trial · 重置后另试**

**UX.md**　`Preview task` → `Due · Friday`　·　Undo / 返回　`Edit task`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Edit task
Write the Friday update
Studio
Due · Friday
Remove date
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Let the red capture action accept a title alone. When date detection is wrong, remove only the interpretation and keep the original phrase.

快速记录只需标题，取消日期识别保留原文。

Focus the task name first. Offer date and project as optional chips, with a preview of interpreted dates.

**Trade-off · 取舍**　A required multi-field form interrupts quick capture.

**Check in your project · 项目验收**　Remove an inferred date before saving and verify the unmodified title survives.

**Study prompt · 用户验证**　For travel notes keep extracted destinations independent of prose. Ask which calendar date would actually be set.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Slack](https://github.com/Billy775326/frontend-md/wiki/Example-slack) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-todoist) · [Zapier →](https://github.com/Billy775326/frontend-md/wiki/Example-zapier)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/todoist.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L597) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-todoist)
