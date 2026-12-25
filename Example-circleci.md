**CircleCI · 偶发测试失败分析**

**Review flaky test history**　Pin the failed test output to the commit. Keep the timeout available after a passing rerun for comparison. 把首轮失败输出钉在提交号下，重跑成功后仍能核对超时原因。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　这次测试通过是否能证明开发者刚刚修过代码？请对照两次尝试给出理由。

<a name="example-circleci"></a>

**Same action · 同一步操作**　`Run again` → `Attempt 2 passed`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png" width="49%" align="top" alt="CircleCI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png" width="49%" align="top" alt="CircleCI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png" width="100%" align="top" alt="CircleCI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png" width="100%" align="top" alt="CircleCI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-circleci)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Test history**
>
> Separate an intermittent timeout from a persistent test failure.

**Base example · 基础示例**　`Run again` → `Attempt 2 passed`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Commit 20dc
checkout.spec
Attempt 1 failed
Timeout · waiting for order summary
Attempt 2 passed
Same commit · History retained
View first attempt
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/circleci/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/circleci-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L17)

**Visual reference · 视觉参考**　Light gray bands and deep navy panels create a natural boundary between summary and diagnostics.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅灰区排列历次结果，深蓝区看日志，重试通过保留失败记录。

**Same action · 同一步操作**　`Run again` → `Attempt 2 passed`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
20dc
Timeout
Retry passed
Commit 20dc
checkout.spec
Attempt 1 failed
Timeout · waiting for order summary
Attempt 2 passed
Same commit · History retained
View first attempt
Pin first log
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/circleci/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/circleci-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L17)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A CI maintainer needs to decide whether a passing retry erased evidence of a flaky checkout test.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#circleci`

Reset before each trial. Keep the steps within a trial together. Open **Test context** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Test context**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　固定首轮日志，重跑同一提交，确认两次结果共存，回到第一次。

`Pin first log` → `Run again` → `View first attempt`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L10)

**Separate trial · 重置后另试**

**UX.md**　`Pin first log` → `20dc · Attempt 1`　·　Undo / 返回　`Unpin log`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Commit 20dc
checkout.spec
Attempt 1 failed
Timeout · waiting for order summary
Run again
Unpin log
20dc · Attempt 1
checkout.spec · Timeout waiting for order summary
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Retry boundary · 重试范围](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/retry.md)　Open the previous failure from its pale history row while a retry runs. A new commit starts another comparison group even on the same branch.

重试保留旧失败入口，新提交重新分组。

Line up attempts by commit and expose the selected failure output below.

**Trade-off · 取舍**　A single green badge for the last retry conceals earlier failures.

**Check in your project · 项目验收**　Rerun once successfully. The failed attempt and its log remain accessible.

**Study prompt · 用户验证**　In batch testing bind artifacts to attempt IDs. Count retries people mistake for a code fix.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Algolia](https://github.com/Billy775326/frontend-md/wiki/Example-algolia) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-circleci) · [ClickHouse →](https://github.com/Billy775326/frontend-md/wiki/Example-clickhouse)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/circleci.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L349) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-circleci)
