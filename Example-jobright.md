**Jobright · 职位匹配初筛**

**Triage job matches**　Show which portfolio evidence supports each recommendation. Hiding a role must remove its explanation and undo must restore the original rank. 按职位展开匹配证据，忽略后同步移除该条依据，撤销时按原排序恢复。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　有个混合办公的职位想再考虑一下。找回它并指出作品集中哪项经验能证明匹配。

<a name="example-jobright"></a>

**Same action · 同一步操作**　`Dismiss` → `1 job hidden`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design.png" width="49%" align="top" alt="Jobright · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design-ux.png" width="49%" align="top" alt="Jobright · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design.png" width="100%" align="top" alt="Jobright · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design-ux.png" width="100%" align="top" alt="Jobright · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-jobright)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Design roles in Portland**
>
> Find a role that combines interface design and prototyping.

**Base example · 基础示例**　`Dismiss` → `1 job hidden`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Full-time
Portland · Hybrid
1 job hidden
Undo dismissal
Design engineer
Paper Studio · Experience with accessible components
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/jobright/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jobright-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L65)

**Visual reference · 视觉参考**　Mint bands create clear groups while condensed display type gives titles prominence over supporting criteria.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　薄荷色分组区分待看和已看，职位旁列出匹配依据，撤销忽略后回原位。

**Same action · 同一步操作**　`Dismiss` → `1 job hidden`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hidden for this visit. Your portfolio and other applications are unchanged.
Check portfolio fit
Portland · Portfolio evidence
Full-time
Portland · Hybrid
1 job hidden
Undo dismissal
Design engineer
Paper Studio · Experience with accessible components
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/jobright/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jobright-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L117)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A candidate screening hybrid roles wants to reconsider a dismissal after checking evidence from a portfolio.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#jobright`

Reset before each trial. Keep the steps within a trial together. Open **Search preferences** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Search preferences**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　检查无障碍作品匹配项，忽略职位，再撤销并确认匹配依据仍在。

`Check portfolio fit` → `Dismiss` → `Undo dismissal`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L66)

**Separate trial · 重置后另试**

**UX.md**　`Check portfolio fit` → `Accessible forms`　·　Undo / 返回　`Hide criteria`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide criteria
Portland · Portfolio evidence
Full-time
Portland · Hybrid
Interaction designer
Field Lab · Portfolio matches the prototyping requirement
Dismiss
Design engineer
Paper Studio · Experience with accessible components
Role | Evidence
Interaction designer | Product prototypes
Design engineer | Accessible forms
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Queue decisions · 队列处理](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/queue.md)　Keep dismiss beside the match reasons in the mint group. A recruiter rejecting an applicant needs a recorded decision beyond this personal shortlist.

个人列表可原位撤销忽略。正式拒绝候选人需另留记录。

Group jobs by review state and show a short reason for each match. Place Save alongside the job and offer recovery after dismissal.

**Trade-off · 取舍**　A score-only ranking hides a missing requirement behind a confident number.

**Check in your project · 项目验收**　Dismiss one filtered job, undo and confirm its reason and prior position return.

**Study prompt · 用户验证**　For admissions screening keep evidence separate from interview decisions. Watch for an unintended permanent rejection.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Hugging Face](https://github.com/Billy775326/frontend-md/wiki/Example-huggingface) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-jobright) · [LangChain →](https://github.com/Billy775326/frontend-md/wiki/Example-langchain)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/jobright.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L77) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-jobright)
