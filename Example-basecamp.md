[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Basecamp · 项目进度汇报

**Collect project check-ins**

**给参与者的任务**　上周漏答了问题，这周只想先打草稿。补答并反悔一次，说明哪一期的内容仍然可见。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A teammate answering an overdue check-in needs to keep this week’s response private.

**体验目标**　彩纸式分组按日期归档，黄色标记待答问题，补答旧问题不影响本期。

Both images show the result of **Reply to May 1**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Weekly check-ins**
>
> Catch up with two weeks of project questions.

**Base example · 基础示例**　`Reply to May 1` → `May 1 · Answered`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
May 8 · Unanswered
What needs attention?
May 1 · Answered
Which milestone did we finish?
The onboarding walkthrough.
Undo reply
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/basecamp-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/basecamp/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L14)

[![Basecamp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png)

**Visual reference · 视觉参考**　Pastel paper, blue actions and marker-like yellow highlights give updates a document rhythm.

## DESIGN.md + UX.md

Keep one reply draft per check-in date. Answering the previous question must leave this week’s question and unfinished response intact. 按日期隔离每周问答，补答上期后本周仍是未答，草稿可以接着写。

**Same action · 同一步操作**　`Reply to May 1` → `May 1 · Answered`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Draft May 8 reply
Current check-in
May 8 · Unanswered
What needs attention?
May 1 · Answered
Which milestone did we finish?
The onboarding walkthrough.
Undo reply
Check-in history
May 1
May 8
Response recorded
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/basecamp-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/basecamp/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L16)

[![Basecamp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#basecamp`

Reset before each trial. Keep the steps within a trial together. Open **Team updates** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Team updates**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先写本期草稿，再补答五月一日，撤销旧回复，核对五月八日草稿。

`Draft May 8 reply` → `Reply to May 1` → `Undo reply`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L10)

**Separate trial · 重置后另试**

**UX.md**　`Draft May 8 reply` → `May 8 draft`　·　Undo / 返回　`Hide May 8 draft`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide May 8 draft
Current check-in
May 8 draft ·
May 8 · Unanswered
What needs attention?
May 1 · Previous question
Which milestone did we finish?
The onboarding walkthrough.
Reply to May 1
~~~

</details>

## Review · 设计评审

Group reports by question and date. Highlight unanswered items and offer a reply in context.

**Trade-off · 取舍**　A scorecard turns narrative updates into unexplained completion counts.

**Check in your project · 项目验收**　Reply to an older prompt and verify the latest prompt remains unanswered.

**Study prompt · 用户验证**　For recurring attendance bind answers to an occurrence. Ask which week still awaits a response.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/basecamp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L493) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Arc](https://github.com/Billy775326/frontend-md/wiki/Example-arc) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Cal.com →](https://github.com/Billy775326/frontend-md/wiki/Example-cal)
