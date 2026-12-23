[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Todoist · 快速记录待办

**Capture a task quickly**

**给参与者的任务**　标题写的是周五简报，但你还没定截止日。怎样保留这几个字并取消日程安排？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A writer uses Friday in the title of a recurring report without intending to set a due date.

**体验目标**　暖白底单一红色入口优先记录标题，移除识别出的日期不破坏原文。

Both images show the result of **Remove date**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/todoist-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/todoist/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L182)

[![Todoist · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png)

**Visual reference · 视觉参考**　A single tactile red action stands out on warm neutral surfaces and pastel tiles.

## DESIGN.md + UX.md

Review the exact typed title and inferred date as separate values. Removing the suggestion should leave the word Friday in the original text. 把识别到的日期与标题分开复核，移除提醒不会删掉标题里的星期五。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/todoist-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/todoist/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L219)

[![Todoist · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#todoist`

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

## Review · 设计评审

Focus the task name first. Offer date and project as optional chips, with a preview of interpreted dates.

**Trade-off · 取舍**　A required multi-field form interrupts quick capture.

**Check in your project · 项目验收**　Remove an inferred date before saving and verify the unmodified title survives.

**Study prompt · 用户验证**　For travel notes keep extracted destinations independent of prose. Ask which calendar date would actually be set.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/todoist.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L597) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Slack](https://github.com/Billy775326/frontend-md/wiki/Example-slack) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Zapier →](https://github.com/Billy775326/frontend-md/wiki/Example-zapier)
