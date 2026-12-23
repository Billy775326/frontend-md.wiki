[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Backend, Database & DevOps · 后端、数据库与运维

<a name="examples"></a>

<details>
<summary>Browse 18 examples · 按任务选择示例（18）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Algolia](https://github.com/Billy775326/frontend-md/wiki/Example-algolia) | Tune search relevance · 搜索相关性调优 |
| [CircleCI](https://github.com/Billy775326/frontend-md/wiki/Example-circleci) | Review flaky test history · 偶发测试失败分析 |
| [ClickHouse](https://github.com/Billy775326/frontend-md/wiki/Example-clickhouse) | Inspect query performance · 查询性能排查 |
| [Composio](https://github.com/Billy775326/frontend-md/wiki/Example-composio) | Connect an integration · 外部工具接入 |
| [Databricks](https://github.com/Billy775326/frontend-md/wiki/Example-databricks) | Trace a dataset upstream · 数据血缘追溯 |
| [Docker](https://github.com/Billy775326/frontend-md/wiki/Example-docker) | Select a container image · 容器镜像选择 |
| [HashiCorp](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp) | Review infrastructure changes · 基础设施变更审核 |
| [Mixpanel](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel) | Investigate funnel drop-off · 漏斗流失分析 |
| [MongoDB](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb) | Explore nested documents · 嵌套文档浏览 |
| [Netlify](https://github.com/Billy775326/frontend-md/wiki/Example-netlify) | Review a site preview · 站点预览验收 |
| [Oracle](https://github.com/Billy775326/frontend-md/wiki/Example-oracle) | Reconcile purchase records · 采购单据核对 |
| [PlanetScale](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale) | Compare schema branches · 数据库分支差异检查 |
| [PostHog](https://github.com/Billy775326/frontend-md/wiki/Example-posthog) | Link a replay to an event · 会话回放定位 |
| [Prisma](https://github.com/Billy775326/frontend-md/wiki/Example-prisma) | Inspect model relations · 数据模型关系查看 |
| [Sanity](https://github.com/Billy775326/frontend-md/wiki/Example-sanity) | Preview editorial changes · 内容发布前预览 |
| [Sentry](https://github.com/Billy775326/frontend-md/wiki/Example-sentry) | Prioritize recurring errors · 重复异常分诊 |
| [Snowflake](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake) | Inspect compute usage · 计算用量核对 |
| [Supabase](https://github.com/Billy775326/frontend-md/wiki/Example-supabase) | Edit a database row · 数据库单行编辑 |

</details>

Preserve resource identity as telemetry changes. Distinguish a requested operation from a confirmed state.

数据刷新时保持资源身份，分清已请求、执行中和已确认。

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## Algolia · 搜索相关性调优

**Tune search relevance**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/algolia/UX.md)

**User journey · 用户旅程**　A merchandiser needs to know who loses visibility when a title boost promotes one product.

**体验目标**　深色区固定查询，浅色双列对照排名，调权时保留原基线。

Both images show the result of **Boost title**. 两版在同一步截图，其他操作见下方试走路径。

Keep the original ranks fixed and expose directional changes for all hits. A boost should reveal displaced products as well as the winner.

**Base example · 基础示例**　`Boost title` → `Moved up 2`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/algolia-design.png)

**Same action · 同一步操作**　`Boost title` → `Moved up 2`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/algolia-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Algolia · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png) | [![Algolia · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Boost title</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Query settings**，按 Esc 返回，核对操作结果是否保留。

显示位次变化，调高标题权重，找出上升两位的结果，再恢复原排序。

`Show movement` → `Boost title` → `Use baseline`

**UX.md**　`Show movement` → `No rank changes`　·　Undo / 返回　`Hide movement`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-algolia) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L1) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## CircleCI · 偶发测试失败分析

**Review flaky test history**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/circleci/UX.md)

**User journey · 用户旅程**　A CI maintainer needs to decide whether a passing retry erased evidence of a flaky checkout test.

**体验目标**　浅灰区排列历次结果，深蓝区看日志，重试通过保留失败记录。

Both images show the result of **Run again**. 两版在同一步截图，其他操作见下方试走路径。

Pin the failed test output to the commit. Keep the timeout available after a passing rerun for comparison.

**Base example · 基础示例**　`Run again` → `Attempt 2 passed`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/circleci-design.png)

**Same action · 同一步操作**　`Run again` → `Attempt 2 passed`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/circleci-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![CircleCI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png) | [![CircleCI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Run again</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Test context**，按 Esc 返回，核对操作结果是否保留。

固定首轮日志，重跑同一提交，确认两次结果共存，回到第一次。

`Pin first log` → `Run again` → `View first attempt`

**UX.md**　`Pin first log` → `20dc · Attempt 1`　·　Undo / 返回　`Unpin log`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L17)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-circleci) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L17) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## ClickHouse · 查询性能排查

**Inspect query performance**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/clickhouse/UX.md)

**User journey · 用户旅程**　A query analyst needs to separate elapsed time from scan volume without switching the query under inspection.

**体验目标**　亮黄突出当前指标，按扫描量排序后仍用查询标识关联详情。

Both images show the result of **Sort by rows**. 两版在同一步截图，其他操作见下方试走路径。

Compare the largest scan with the longest duration by query ID. A pinned query must remain the reference when the sort changes.

**Base example · 基础示例**　`Sort by rows` → `Largest scan first`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clickhouse-design.png)

**Same action · 同一步操作**　`Sort by rows` → `Largest scan first`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clickhouse-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![ClickHouse · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png) | [![ClickHouse · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Sort by rows</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Query window**，按 Esc 返回，核对操作结果是否保留。

按扫描量重排，对比 q93 与 q71，再按耗时还原，核对选中项。

`Sort by rows` → `Compare with q93` → `Sort by time`

**UX.md**　`Compare with q93` → `67 M more rows`　·　Undo / 返回　`Close query comparison`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L32)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-clickhouse) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L27) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Composio · 外部工具接入

**Connect an integration**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/composio/UX.md)

**User journey · 用户旅程**　A workspace owner wants to back out of a calendar authorization without granting even partial access.

**体验目标**　深色面板先列目标账号与权限，蓝色连接操作取消后保持未连接。

Both images show the result of **Cancel authorization**. 两版在同一步截图，其他操作见下方试走路径。

Translate requested access into a read and write summary beside the target account. After cancellation show that neither permission was granted.

**Base example · 基础示例**　`Cancel authorization` → `Disconnected`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/composio-design.png)

**Same action · 同一步操作**　`Cancel authorization` → `Disconnected`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/composio-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Composio · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png) | [![Composio · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Cancel authorization</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Access details**，按 Esc 返回，核对操作结果是否保留。

检查读取范围，取消授权，重新查看账号，核对实际授权状态。

`Review permission scope` → `Cancel authorization` → `Review access`

**UX.md**　`Review permission scope` → `Read requested`　·　Undo / 返回　`Hide scope`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L47)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-composio) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L49) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Databricks · 数据血缘追溯

**Trace a dataset upstream**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/databricks/UX.md)

**User journey · 用户旅程**　A steward investigating a sales discrepancy needs the exact raw ancestor of a cleaned table.

**体验目标**　暖灰分区固定数据集，等宽路径逐层追溯，返回时保留版本。

Both images show the result of **Trace upstream**. 两版在同一步截图，其他操作见下方试走路径。

Turn the lineage path into a versioned job trace. Preserve the original dataset revision as earlier ancestors come into view.

**Base example · 基础示例**　`Trace upstream` → `orders_raw`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/databricks-design.png)

**Same action · 同一步操作**　`Trace upstream` → `orders_raw`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/databricks-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Databricks · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png) | [![Databricks · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Trace upstream</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Data catalogue**，按 Esc 返回，核对操作结果是否保留。

追到原始订单，查看两段作业，再回到清洗表第四版核对路径。

`Trace upstream` → `Show job path` → `Back to clean_orders · v4`

**UX.md**　`Show job path` → `28 → sales_daily`　·　Undo / 返回　`Hide job path`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L67)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-databricks) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L62) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Docker · 容器镜像选择

**Select a container image**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/docker/UX.md)

**User journey · 用户旅程**　A developer pulling a sample image for an ARM laptop needs its matching immutable digest.

**体验目标**　深色命令区联动平台和标签，切换架构后核对复制的摘要。

Both images show the result of **ARM64**. 两版在同一步截图，其他操作见下方试走路径。

Inspect the architecture and digest as one pull target. Flag abbreviated digests as previews so the sample cannot be mistaken for a runnable command.

**Base example · 基础示例**　`ARM64` → `sha256:1f9d`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/docker-design.png)

**Same action · 同一步操作**　`ARM64` → `sha256:1f9d`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/docker-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Docker · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png) | [![Docker · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png) |

<details>
<summary>Try both pages · 试一试　ARM64</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Image details**，按 Esc 返回，核对操作结果是否保留。

先核对目标架构，切到 ARM64，再回 AMD64，检查摘要和命令始终对应。

`Inspect target` → `ARM64` → `AMD64`

**UX.md**　`Inspect target` → `amd64 · 7c23`　·　Undo / 返回　`Close target`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L85)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-docker) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L73) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## HashiCorp · 基础设施变更审核

**Review infrastructure changes**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/hashicorp/UX.md)

**User journey · 用户旅程**　An operator needs to isolate destructive plan entries while retaining the total scope of a staging change.

**体验目标**　产品色标识工具，文字区分增减，筛选删除项仍能看到整体变更量。

Both images show the result of **Removals only**. 两版在同一步截图，其他操作见下方试走路径。

Keep the destructive resource name in a dedicated review line. Summarize the whole plan separately from the active filter.

**Base example · 基础示例**　`Removals only` → `1 of 3 changes`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hashicorp-design.png)

**Same action · 同一步操作**　`Removals only` → `1 of 3 changes`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hashicorp-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![HashiCorp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png) | [![HashiCorp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Removals only</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Workspace**，按 Esc 返回，核对操作结果是否保留。

只看删除项，确认资源所属环境，再回到完整计划清点三类变更。

`Removals only` → `Review removal` → `All changes`

**UX.md**　`Review removal` → `1 add · 1 edit · 1 delete`　·　Undo / 返回　`Close removal review`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L100)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L87) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Mixpanel · 漏斗流失分析

**Investigate funnel drop-off**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/mixpanel/UX.md)

**User journey · 用户旅程**　A growth analyst needs to compare abandonment across cohorts of unequal sizes.

**体验目标**　浅色刻度对齐漏斗步骤，切换人群后同步核对分母与时间窗。

Both images show the result of **Returning**. 两版在同一步截图，其他操作见下方试走路径。

Show loss at each transition alongside overall conversion. Recalculate drop-offs from the selected cohort within the same seven days.

**Base example · 基础示例**　`Returning` → `96 / 120`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mixpanel-design.png)

**Same action · 同一步操作**　`Returning` → `96 / 120`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mixpanel-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Mixpanel · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png) | [![Mixpanel · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Returning</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Funnel definition**，按 Esc 返回，核对操作结果是否保留。

看流失人数，切换到回访用户，核对七天窗口和分母，再切回。

`Show drop-offs` → `Returning` → `New visitors`

**UX.md**　`Show drop-offs` → `240 before start`　·　Undo / 返回　`Hide drop-offs`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L115)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L95) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## MongoDB · 嵌套文档浏览

**Explore nested documents**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/mongodb/UX.md)

**User journey · 用户旅程**　A developer needs to identify the second shipping item without accidentally addressing the first object.

**体验目标**　浅色树形区显示字段类型，复制嵌套路径保留数组下标。

Both images show the result of **Expand item 1**. 两版在同一步截图，其他操作见下方试走路径。

Switch the field path between dot syntax and JSON Pointer. Preserve the selected array position when descending into city.

**Base example · 基础示例**　`Expand item 1` → `items[1].city`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mongodb-design.png)

**Same action · 同一步操作**　`Expand item 1` → `items[1].city`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mongodb-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![MongoDB · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png) | [![MongoDB · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Expand item 1</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Collection**，按 Esc 返回，核对操作结果是否保留。

展开第二项，切为 JSON Pointer，收起再展开，核对数组下标和城市。

`Expand item 1` → `Use JSON Pointer` → `Use dot path` → `Collapse` → `Expand item 1`

**UX.md**　`Use JSON Pointer` → `/items/1`　·　Undo / 返回　`Use dot path`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L134)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L107) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Netlify · 站点预览验收

**Review a site preview**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/netlify/UX.md)

**User journey · 用户旅程**　A reviewer writing feedback must keep the preview attached to the build originally inspected.

**体验目标**　白色预览区固定构建版本，出现新构建也不替换正在验收的页面。

Both images show the result of **Finish newer build**. 两版在同一步截图，其他操作见下方试走路径。

Record review notes against build 41. A newer build may announce readiness but must never inherit a draft for the older preview.

**Base example · 基础示例**　`Finish newer build` → `Build 42 ready`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/netlify-design.png)

**Same action · 同一步操作**　`Finish newer build` → `Build 42 ready`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/netlify-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Netlify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png) | [![Netlify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Finish newer build</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build context**，按 Esc 返回，核对操作结果是否保留。

先在 41 上写批注，再让 42 完成，确认原预览和批注归属后重放。

`Annotate build 41` → `Finish newer build` → `Replay build`

**UX.md**　`Annotate build 41` → `Review for #41`　·　Undo / 返回　`Hide review note`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L148)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-netlify) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L120) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Oracle · 采购单据核对

**Reconcile purchase records**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/oracle/UX.md)

**User journey · 用户旅程**　An accounts clerk wants to reconcile a cable invoice with the quantity actually received.

**体验目标**　暖灰分层并排核对订单、收货与发票，展开差异仍保留原值。

Both images show the result of **Inspect mismatch**. 两版在同一步截图，其他操作见下方试走路径。

Restrict reconciliation to rows with unequal quantities. Show the outstanding unit count beside each exception before inspecting its receipt.

**Base example · 基础示例**　`Inspect mismatch` → `Receipt R-12`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/oracle-design.png)

**Same action · 同一步操作**　`Inspect mismatch` → `Receipt R-12`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/oracle-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Oracle · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png) | [![Oracle · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Inspect mismatch</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Source documents**，按 Esc 返回，核对操作结果是否保留。

只看例外，查看收货凭证，再关闭凭证核对缺口是否仍有四件。

`Only exceptions` → `Inspect mismatch` → `Close receipt`

**UX.md**　`Only exceptions` → `4 cables outstanding`　·　Undo / 返回　`All items`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L159)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-oracle) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L133) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## PlanetScale · 数据库分支差异检查

**Compare schema branches**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/planetscale/UX.md)

**User journey · 用户旅程**　A schema reviewer needs to catch a change that becomes destructive when branch direction reverses.

**体验目标**　等宽差异区固定源和目标，交换分支后对应列的增减方向翻转。

Both images show the result of **Swap branches**. 两版在同一步截图，其他操作见下方试走路径。

Keep an explicit before and after schema beside the diff. Reversing branches must also reverse which side would lose values.

**Base example · 基础示例**　`Swap branches` → `DROP COLUMN`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/planetscale-design.png)

**Same action · 同一步操作**　`Swap branches` → `DROP COLUMN`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/planetscale-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![PlanetScale · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png) | [![PlanetScale · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Swap branches</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Schema notes**，按 Esc 返回，核对操作结果是否保留。

查看两侧字段，交换源与目标，解释删除风险，再恢复方向。

`Compare schemas` → `Swap branches` → `Reset branches`

**UX.md**　`Compare schemas` → `region absent`　·　Undo / 返回　`Hide schemas`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L173)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L148) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## PostHog · 会话回放定位

**Link a replay to an event**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/posthog/UX.md)

**User journey · 用户旅程**　A researcher needs to inspect a checkout error without moving an earlier bookmark.

**体验目标**　暖色边栏承载事件说明，定位错误后从原时间继续回放。

Both images show the result of **Inspect error**. 两版在同一步截图，其他操作见下方试走路径。

Bookmark playback before seeking to the error. Offer a return to the captured time without forcing replay from the beginning.

**Base example · 基础示例**　`Inspect error` → `00:42 paused`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/posthog-design.png)

**Same action · 同一步操作**　`Inspect error` → `00:42 paused`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/posthog-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![PostHog · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png) | [![PostHog · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Inspect error</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Recording**，按 Esc 返回，核对操作结果是否保留。

标记六秒处，定位四十二秒的错误，返回后核对标记仍属原时刻。

`Bookmark 00:06` → `Inspect error` → `Return to start`

**UX.md**　`Bookmark 00:06` → `Saved · 00:06`　·　Undo / 返回　`Clear bookmark`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L200)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-posthog) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L156) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Prisma · 数据模型关系查看

**Inspect model relations**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/prisma/UX.md)

**User journey · 用户旅程**　A developer following a self-referencing manager relation needs to return by record identity.

**体验目标**　白色卡片只展开相邻关系，自引用可逐级返回，避免无限展开。

Both images show the result of **Follow manager**. 两版在同一步截图，其他操作见下方试走路径。

Label every hop by record ID and depth. A self-reference should extend the breadcrumb by one level, with a direct return to Kai.

**Base example · 基础示例**　`Follow manager` → `manager.manager`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/prisma-design.png)

**Same action · 同一步操作**　`Follow manager` → `manager.manager`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/prisma-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Prisma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png) | [![Prisma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Follow manager</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Model fields**，按 Esc 返回，核对操作结果是否保留。

展示记录编号，向上跟随一次，再回到 Kai，确认重复模型没有混淆层级。

`Trace record IDs` → `Follow manager` → `Back to Kai`

**UX.md**　`Trace record IDs` → `Depth 1 · Kai`　·　Undo / 返回　`Hide ID path`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L214)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-prisma) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L165) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Sanity · 内容发布前预览

**Preview editorial changes**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/sanity/UX.md)

**User journey · 用户旅程**　An editor waiting for two previews needs to know which revision is safe to review.

**体验目标**　深色面板标注预览修订，迟到响应不得覆盖新内容。

Both images show the result of **Receive late preview**. 两版在同一步截图，其他操作见下方试走路径。

Expose request order alongside the preview revision. When a stale response arrives, record the discard and retain the newer article.

**Base example · 基础示例**　`Receive late preview` → `Older response ignored`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sanity-design.png)

**Same action · 同一步操作**　`Receive late preview` → `Older response ignored`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sanity-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Sanity · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png) | [![Sanity · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Receive late preview</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Document**，按 Esc 返回，核对操作结果是否保留。

模拟旧预览迟到，查看请求记录，重放并确认新版标题不回退。

`Receive late preview` → `Trace requests` → `Replay`

**UX.md**　`Trace requests` → `v18 → displayed`　·　Undo / 返回　`Close trace`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L232)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-sanity) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L175) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Sentry · 重复异常分诊

**Prioritize recurring errors**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/sentry/UX.md)

**User journey · 用户旅程**　An incident lead needs to distinguish the noisiest exception from the one affecting the most people.

**体验目标**　紫色背景突出当前异常组，事件数和影响人数分列，排序保留堆栈归属。

Both images show the result of **Sort by users**. 两版在同一步截图，其他操作见下方试走路径。

Compare frequency against reach on separate scales. Keep the active stack tied to Login even if Upload moves to the first row.

**Base example · 基础示例**　`Sort by users` → `Most users first`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sentry-design.png)

**Same action · 同一步操作**　`Sort by users` → `Most users first`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sentry-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Sentry · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png) | [![Sentry · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Sort by users</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Tracking window**，按 Esc 返回，核对操作结果是否保留。

比较影响范围，按用户重排，再按事件恢复，分别找出两个第一名。

`Compare impact` → `Sort by users` → `Sort by events`

**UX.md**　`Compare impact` → `Widest reach`　·　Undo / 返回　`Close impact`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L243)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-sentry) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L186) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Snowflake · 计算用量核对

**Inspect compute usage**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/snowflake/UX.md)

**User journey · 用户旅程**　A warehouse analyst reconciling overnight usage needs to place a spike on the right local day.

**体验目标**　冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

Both images show the result of **Inspect spike**. 两版在同一步截图，其他操作见下方试走路径。

Translate the whole cross-midnight interval to a single explicit offset. Keep the job ID and usage fixed while labels roll to the next date.

**Base example · 基础示例**　`Inspect spike` → `May 03`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/snowflake-design.png)

**Same action · 同一步操作**　`Inspect spike` → `May 03`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/snowflake-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Snowflake · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png) | [![Snowflake · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Inspect spike</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Metering**，按 Esc 返回，核对操作结果是否保留。

展开跨日峰值，切到东八区再切回，核对时间变动和用量不变。

`Inspect spike` → `Use UTC+08` → `Return to UTC`

**UX.md**　`Use UTC+08` → `06:00`　·　Undo / 返回　`Return to UTC`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L262)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L208) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Supabase · 数据库单行编辑

**Edit a database row**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/supabase/UX.md)

**User journey · 用户旅程**　An administrator editing a city must keep the draft on its original row after the grid reverses.

**体验目标**　绿色保存只作用于当前主键，表格重新排序不改变编辑对象。

Both images show the result of **Reverse sort**. 两版在同一步截图，其他操作见下方试走路径。

Review the draft against the row primary key before saving. Keep the pending value tied to #7 even when Tokyo becomes the first record.

**Base example · 基础示例**　`Reverse sort` → `Descending`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/supabase-design.png)

**Same action · 同一步操作**　`Reverse sort` → `Descending`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/supabase-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Supabase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png) | [![Supabase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Reverse sort</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Table schema**，按 Esc 返回，核对操作结果是否保留。

检查第七行草稿，倒序排列再恢复，核对待保存的城市与主键。

`Review row #7` → `Reverse sort` → `Ascending order`

**UX.md**　`Review row #7` → `Pending · #7`　·　Undo / 返回　`Edit draft`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L283)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-supabase) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L216) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
