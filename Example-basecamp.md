[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Basecamp · 项目进度汇报

**Collect project check-ins**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/basecamp/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L493) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L14)

## DESIGN.md

**Visual reference · 视觉参考**　Pastel paper, blue actions and marker-like yellow highlights give updates a document rhythm.

The main task comes first. **Team updates** follows below. 主任务在上，相关资料在页面下方。

[![Basecamp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/basecamp/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L16)

**UX.md**　`Draft May 8 reply` → `May 8 draft`　·　Undo / 返回　`Hide May 8 draft`

Keep one reply draft per check-in date. Answering the previous question must leave this week’s question and unfinished response intact. 按日期隔离每周问答，补答上期后本周仍是未答，草稿可以接着写。

[![Basecamp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#basecamp`

`Reply to May 1` → `May 1 · Answered`

Reset the UX version before trying the second image. **UX.md**　`Draft May 8 reply` → `May 8 draft`　·　Undo / 返回　`Hide May 8 draft`

切换到第二版并重置，再按上面的操作复现右图。打开 **Team updates**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Group reports by question and date. Highlight unanswered items and offer a reply in context.

彩纸式分组按日期归档，黄色标记待答问题，补答旧问题不影响本期。

**Trade-off · 取舍**　A scorecard turns narrative updates into unexplained completion counts.

**Check in your project · 项目验收**　Reply to an older prompt and verify the latest prompt remains unanswered.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/basecamp.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Arc](https://github.com/Billy775326/frontend-md/wiki/Example-arc) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Cal.com →](https://github.com/Billy775326/frontend-md/wiki/Example-cal)
