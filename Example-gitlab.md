**GitLab · 流水线失败定位**

**Locate a failed pipeline stage**　Trace the two blocked jobs back to Tests before retry. Explicitly exclude the successful build from the proposed run. 沿流水线查看阻塞依赖，重试预览列出下游任务并明确已成功的构建不重跑。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　表单测试失败后，哪几项工作会重跑，哪项可以复用？先确认范围再取消。

<a name="example-gitlab"></a>

**Same action · 同一步操作**　`Preview retry` → `3 jobs in scope`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png" width="49%" align="top" alt="GitLab · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png" width="49%" align="top" alt="GitLab · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png" width="100%" align="top" alt="GitLab · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png" width="100%" align="top" alt="GitLab · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-gitlab)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Pipeline #240**
>
> Review which jobs depend on the failed form test.

**Base example · 基础示例**　`Preview retry` → `3 jobs in scope`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Build ✓
→
Tests ×
→
Docs · Blocked
Package · Blocked
test:forms     failed
Expected input value to survive a retry
Cancel retry
3 jobs in scope
Tests, Docs and Package · Build will be reused.
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/gitlab/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitlab-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L50)

**Visual reference · 视觉参考**　Square graphite sections and mono labels give stage names and identifiers distinct weight.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　方形阶段块串联依赖，失败项旁预览重试范围，避免误跑整个流水线。

**Same action · 同一步操作**　`Preview retry` → `3 jobs in scope`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Build ✓
→
Tests ×
→
Docs · Blocked
Package · Blocked
test:forms     failed
Expected input value to survive a retry
Cancel retry
3 jobs in scope
Tests, Docs and Package · Build will be reused.
Trace blockers
Reused
Build
Retry
Tests
Dependents
Docs and Package
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/gitlab/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitlab-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L75)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A release engineer wants to retry one broken test without rerunning a successful build.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#gitlab`

Reset before each trial. Keep the steps within a trial together. Open **Pipeline details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Pipeline details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　跟踪阻塞依赖，预览重跑范围，再取消并核对失败状态。

`Trace blockers` → `Preview retry` → `Cancel retry`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L46)

**Separate trial · 重置后另试**

**UX.md**　`Trace blockers` → `Tests → Docs`　·　Undo / 返回　`Hide dependencies`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Build ✓
→
Tests ×
→
Docs · Blocked
Package · Blocked
test:forms     failed
Expected input value to survive a retry
Preview retry
No retry scheduled
Hide dependencies
Tests → Docs
Tests → Package
Build · Reused
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Retry boundary · 重试范围](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/retry.md)　Place retry on the failed square stage and preview dependent jobs. Require a second decision when downstream jobs would deploy externally.

阶段内重试先列依赖，触发外部部署需另行确认。

Connect stages in order. Open the first failed job beside its dependencies and identify the retry scope.

**Trade-off · 取舍**　A single pipeline retry obscures which successful stages would repeat.

**Check in your project · 项目验收**　Select a failed job with two dependents. Preview exactly which jobs a retry includes.

**Study prompt · 用户验证**　For a data pipeline distinguish downstream consumers from reusable inputs. Ask for the exact rerun set before confirmation.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← GitHub](https://github.com/Billy775326/frontend-md/wiki/Example-github) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-gitlab) · [Jenkins →](https://github.com/Billy775326/frontend-md/wiki/Example-jenkins)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/gitlab.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L229) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-gitlab)
