[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Sentry · 重复异常分诊

**Prioritize recurring errors**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sentry-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sentry/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L186)

[![Sentry · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png)

**Visual reference · 视觉参考**　Midnight violet and sharp lime create a strong focal contrast.

## DESIGN.md + UX.md

Compare frequency against reach on separate scales. Keep the active stack tied to Login even if Upload moves to the first row. 分别标出高频故障和受影响人数最多的故障，改排序时保留登录异常堆栈。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sentry-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/sentry/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L243)

[![Sentry · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sentry`

Choose a version and reset before each action. Open **Tracking window** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Tracking window**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use emphasis for the active error group. Keep affected users and event counts in separate columns with a sample stack below.

紫色背景突出当前异常组，事件数和影响人数分列，排序保留堆栈归属。

**Trade-off · 取舍**　Ranking by raw event count alone can bury broad impact.

**Check in your project · 项目验收**　Sort by affected users and verify the selected stack remains tied to the group.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/sentry.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L461) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Sanity](https://github.com/Billy775326/frontend-md/wiki/Example-sanity) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Snowflake →](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake)
