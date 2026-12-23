[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Todoist · 快速记录待办

**Capture a task quickly**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/todoist/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L597) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L194)

## DESIGN.md

**Visual reference · 视觉参考**　A single tactile red action stands out on warm neutral surfaces and pastel tiles.

The main task comes first. **Task details** follows below. 主任务在上，相关资料在页面下方。

[![Todoist · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/todoist/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L234)

**UX.md**　`Preview task` → `Due · Friday`　·　Undo / 返回　`Edit task`

Review the exact typed title and inferred date as separate values. Removing the suggestion should leave the word Friday in the original text. 把识别到的日期与标题分开复核，移除提醒不会删掉标题里的星期五。

[![Todoist · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/todoist-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#todoist`

`Remove date` → `No due date`

Reset the UX version before trying the second image. **UX.md**　`Preview task` → `Due · Friday`　·　Undo / 返回　`Edit task`

切换到第二版并重置，再按上面的操作复现右图。打开 **Task details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Focus the task name first. Offer date and project as optional chips, with a preview of interpreted dates.

暖白底单一红色入口优先记录标题，移除识别出的日期不破坏原文。

**Trade-off · 取舍**　A required multi-field form interrupts quick capture.

**Check in your project · 项目验收**　Remove an inferred date before saving and verify the unmodified title survives.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/todoist.md) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Slack](https://github.com/Billy775326/frontend-md/wiki/Example-slack) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Zapier →](https://github.com/Billy775326/frontend-md/wiki/Example-zapier)
