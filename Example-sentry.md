**Sentry · 重复异常分诊**

**Prioritize recurring errors**　Compare frequency against reach on separate scales. Keep the active stack tied to Login even if Upload moves to the first row. 分别标出高频故障和受影响人数最多的故障，改排序时保留登录异常堆栈。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　如果先处理影响人数最多的问题，你会选哪个？当前堆栈是否属于它？

<a name="example-sentry"></a>

**Same action · 同一步操作**　`Sort by users` → `Most users first`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png" width="49%" align="top" alt="Sentry · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png" width="49%" align="top" alt="Sentry · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png" width="100%" align="top" alt="Sentry · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png" width="100%" align="top" alt="Sentry · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-sentry)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Error triage**
>
> Prioritize failures by how many people they affect.

**Base example · 基础示例**　`Sort by users` → `Most users first`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sort by events
Most users first
Group | Events | Users
Upload | 53 | 42
Login | 420 | 6
Selected: Login
  auth.ts:87  Session expired
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sentry/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sentry-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L186)

**Visual reference · 视觉参考**　Midnight violet and sharp lime create a strong focal contrast.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　紫色背景突出当前异常组，事件数和影响人数分列，排序保留堆栈归属。

**Same action · 同一步操作**　`Sort by users` → `Most users first`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Upload
42 users
Login
6 users
Compare impact
Peak by metric
Sort by events
Most users first
Group | Events | Users
Upload | 53 | 42
Login | 420 | 6
Selected: Login
  auth.ts:87  Session expired
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/sentry/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sentry-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L243)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An incident lead needs to distinguish the noisiest exception from the one affecting the most people.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sentry`

Reset before each trial. Keep the steps within a trial together. Open **Tracking window** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Tracking window**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　比较影响范围，按用户重排，再按事件恢复，分别找出两个第一名。

`Compare impact` → `Sort by users` → `Sort by events`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L144)

**Separate trial · 重置后另试**

**UX.md**　`Compare impact` → `Widest reach`　·　Undo / 返回　`Close impact`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close impact
Peak by metric
Most frequent
Login · 420 events
Widest reach
Upload · 42 users
Sort by users
Most events first
Group | Events | Users
Login | 420 | 6
Upload | 53 | 42
Selected: Login
  auth.ts:87  Session expired
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Selection and detail · 选中与详情](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/inspector.md)　Let the highlighted issue own its stack trace. When a group splits, require an event choice before attributing the trace to either group.

堆栈跟随问题组，分组拆分后先确认事件归属。

Use emphasis for the active error group. Keep affected users and event counts in separate columns with a sample stack below.

**Trade-off · 取舍**　Ranking by raw event count alone can bury broad impact.

**Check in your project · 项目验收**　Sort by affected users and verify the selected stack remains tied to the group.

**Study prompt · 用户验证**　When triaging support reports deduplicate accounts. Count cases where a frequent issue is mistaken for the widest outage.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Sanity](https://github.com/Billy775326/frontend-md/wiki/Example-sanity) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-sentry) · [Snowflake →](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/sentry.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L461) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-sentry)
