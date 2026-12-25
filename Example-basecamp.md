**Basecamp · 项目进度汇报**

**Collect project check-ins**　Keep one reply draft per check-in date. Answering the previous question must leave this week’s question and unfinished response intact. 按日期隔离每周问答，补答上期后本周仍是未答，草稿可以接着写。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　上周漏答了问题，这周只想先打草稿。补答并反悔一次，说明哪一期的内容仍然可见。

<a name="example-basecamp"></a>

**Same action · 同一步操作**　`Reply to May 1` → `May 1 · Answered`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png" width="49%" align="top" alt="Basecamp · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png" width="49%" align="top" alt="Basecamp · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design.png" width="100%" align="top" alt="Basecamp · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/basecamp-design-ux.png" width="100%" align="top" alt="Basecamp · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-basecamp)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/basecamp/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/basecamp-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L14)

**Visual reference · 视觉参考**　Pastel paper, blue actions and marker-like yellow highlights give updates a document rhythm.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　彩纸式分组按日期归档，黄色标记待答问题，补答旧问题不影响本期。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/basecamp/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/basecamp-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L16)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A teammate answering an overdue check-in needs to keep this week’s response private.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#basecamp`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Bind the yellow answer entry to a dated question. A recurring prompt with identical wording needs a fresh draft each period.

回答绑定提问日期，同文案跨期各自保留草稿。

Group reports by question and date. Highlight unanswered items and offer a reply in context.

**Trade-off · 取舍**　A scorecard turns narrative updates into unexplained completion counts.

**Check in your project · 项目验收**　Reply to an older prompt and verify the latest prompt remains unanswered.

**Study prompt · 用户验证**　For recurring attendance bind answers to an occurrence. Ask which week still awaits a response.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Arc](https://github.com/Billy775326/frontend-md/wiki/Example-arc) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-basecamp) · [Cal.com →](https://github.com/Billy775326/frontend-md/wiki/Example-cal)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/basecamp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L493) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-basecamp)
