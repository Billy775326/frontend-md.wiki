**Zapier · 自动化步骤验证**

**Test an automation step**　Follow the source field through the mapping before notifying. Mark stale downstream steps and suspend notification until the new mapping passes. 沿来源字段查看受影响步骤，改字段后旧测试失效，通知等待重测。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　表单改用工作邮箱后，哪些结果还能信任？在通知发出前需要重新测试哪一段？

<a name="example-zapier"></a>

**Same action · 同一步操作**　`Change source field` → `Retest required`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png" width="49%" align="top" alt="Zapier · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png" width="49%" align="top" alt="Zapier · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png" width="100%" align="top" alt="Zapier · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png" width="100%" align="top" alt="Zapier · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-zapier)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **New lead automation**
>
> Map a lead from an incoming form to the contact directory.

**Base example · 基础示例**　`Change source field` → `Retest required`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
01 · Source
Work email
Customer form
02 · Map contact
Retest required
Preview out of date
03 · Notify
Paused
Restore tested mapping
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/zapier/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/zapier-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L192)

**Visual reference · 视觉参考**　Warm cream sections and coffee-colored text make a sequence easy to divide into readable steps.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖色步骤区展示输入、映射与结果，上游修改后标出待重测的下游步骤。

**Same action · 同一步操作**　`Change source field` → `Retest required`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Work email
Map needs retest
Notify paused
Trace dependencies
Customer form
01 · Source
Work email
Customer form
02 · Map contact
Retest required
Preview out of date
03 · Notify
Paused
Restore tested mapping
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/zapier/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/zapier-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L237)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An automation owner changes an input field and needs to know which downstream checks are stale.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#zapier`

Reset before each trial. Keep the steps within a trial together. Open **Workflow settings** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Workflow settings**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　显示依赖，替换来源字段，找出暂停步骤，恢复测试过的映射。

`Trace dependencies` → `Change source field` → `Restore tested mapping`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L142)

**Separate trial · 重置后另试**

**UX.md**　`Trace dependencies` → `Email → Map`　·　Undo / 返回　`Hide dependency path`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide dependency path
Customer form
Email → Map [passed] → Notify [ready]
01 · Source
Email
Customer form
02 · Map contact
Test passed
Valid sample
03 · Notify
Ready
Change source field
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Keep mapping and sample output together in the warm step sequence. After an upstream edit, mark only dependent steps for another test.

映射与样本同一步展示，上游变更只标记受影响的下游。

Show a sample input, mapping and test result in the selected step. Mark dependent previews stale after upstream edits.

**Trade-off · 取舍**　One run-all action makes side effects difficult to isolate.

**Check in your project · 项目验收**　Change an upstream field and verify affected steps require a fresh test before activation.

**Study prompt · 用户验证**　For ETL invalidate only dependent stages. Ask which step can safely run and which mapping requires a fresh sample.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Todoist](https://github.com/Billy775326/frontend-md/wiki/Example-todoist) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-zapier)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/zapier.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L605) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

[↑ Compare · 返回对照图](#user-content-example-zapier)
