[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Backend, Database & DevOps · 后端、数据库与运维

<a name="examples"></a>

[Algolia](#user-content-example-algolia) · [CircleCI](#user-content-example-circleci) · [ClickHouse](#user-content-example-clickhouse) · [Composio](#user-content-example-composio) · [Databricks](#user-content-example-databricks) · [Docker](#user-content-example-docker) · [HashiCorp](#user-content-example-hashicorp) · [Mixpanel](#user-content-example-mixpanel) · [MongoDB](#user-content-example-mongodb) · [Netlify](#user-content-example-netlify) · [Oracle](#user-content-example-oracle) · [PlanetScale](#user-content-example-planetscale) · [PostHog](#user-content-example-posthog) · [Prisma](#user-content-example-prisma) · [Sanity](#user-content-example-sanity) · [Sentry](#user-content-example-sentry) · [Snowflake](#user-content-example-snowflake) · [Supabase](#user-content-example-supabase)

<details>
<summary>All 18 walkthroughs · 按任务打开完整案例（18）</summary>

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

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-algolia"></a>

## Algolia · 搜索相关性调优

**Tune search relevance**　·　`Boost title` → `Moved up 2`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png" width="49%" align="top" alt="Algolia · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png" width="49%" align="top" alt="Algolia · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png" width="100%" align="top" alt="Algolia · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png" width="100%" align="top" alt="Algolia · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-algolia)

</details>

Keep the original ranks fixed and expose directional changes for all hits. A boost should reveal displaced products as well as the winner. 按原排名对齐每项变化，调权后同时看出提升项和被挤下去的结果。

<details>
<summary>Try both pages · 试一试　Boost title</summary>

A merchandiser needs to know who loses visibility when a title boost promotes one product.

深色区固定查询，浅色双列对照排名，调权时保留原基线。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Query settings**，按 Esc 返回，核对操作结果是否保留。

显示位次变化，调高标题权重，找出上升两位的结果，再恢复原排序。

`Show movement` → `Boost title` → `Use baseline`

**UX.md**　`Show movement` → `No rank changes`　·　Undo / 返回　`Hide movement`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L1)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-algolia) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/algolia/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-circleci"></a>

## CircleCI · 偶发测试失败分析

**Review flaky test history**　·　`Run again` → `Attempt 2 passed`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png" width="49%" align="top" alt="CircleCI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png" width="49%" align="top" alt="CircleCI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png" width="100%" align="top" alt="CircleCI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png" width="100%" align="top" alt="CircleCI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-circleci)

</details>

Pin the failed test output to the commit. Keep the timeout available after a passing rerun for comparison. 把首轮失败输出钉在提交号下，重跑成功后仍能核对超时原因。

<details>
<summary>Try both pages · 试一试　Run again</summary>

A CI maintainer needs to decide whether a passing retry erased evidence of a flaky checkout test.

浅灰区排列历次结果，深蓝区看日志，重试通过保留失败记录。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Test context**，按 Esc 返回，核对操作结果是否保留。

固定首轮日志，重跑同一提交，确认两次结果共存，回到第一次。

`Pin first log` → `Run again` → `View first attempt`

**UX.md**　`Pin first log` → `20dc · Attempt 1`　·　Undo / 返回　`Unpin log`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L17)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L17)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-circleci) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/circleci/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-clickhouse"></a>

## ClickHouse · 查询性能排查

**Inspect query performance**　·　`Sort by rows` → `Largest scan first`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png" width="49%" align="top" alt="ClickHouse · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png" width="49%" align="top" alt="ClickHouse · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design.png" width="100%" align="top" alt="ClickHouse · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-design-ux.png" width="100%" align="top" alt="ClickHouse · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-clickhouse)

</details>

Compare the largest scan with the longest duration by query ID. A pinned query must remain the reference when the sort changes. 固定 q71，排序变化时按 ID 比较扫描量与耗时，避免把新首行当成原查询。

<details>
<summary>Try both pages · 试一试　Sort by rows</summary>

A query analyst needs to separate elapsed time from scan volume without switching the query under inspection.

亮黄突出当前指标，按扫描量排序后仍用查询标识关联详情。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Query window**，按 Esc 返回，核对操作结果是否保留。

按扫描量重排，对比 q93 与 q71，再按耗时还原，核对选中项。

`Sort by rows` → `Compare with q93` → `Sort by time`

**UX.md**　`Compare with q93` → `67 M more rows`　·　Undo / 返回　`Close query comparison`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L27)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L32)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-clickhouse) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/clickhouse/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-composio"></a>

## Composio · 外部工具接入

**Connect an integration**　·　`Cancel authorization` → `Disconnected`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png" width="49%" align="top" alt="Composio · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png" width="49%" align="top" alt="Composio · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png" width="100%" align="top" alt="Composio · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png" width="100%" align="top" alt="Composio · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-composio)

</details>

Translate requested access into a read and write summary beside the target account. After cancellation show that neither permission was granted. 按读写分解本次授权，取消后显示未授予任何权限，防止把申请当成已连接。

<details>
<summary>Try both pages · 试一试　Cancel authorization</summary>

A workspace owner wants to back out of a calendar authorization without granting even partial access.

深色面板先列目标账号与权限，蓝色连接操作取消后保持未连接。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Access details**，按 Esc 返回，核对操作结果是否保留。

检查读取范围，取消授权，重新查看账号，核对实际授权状态。

`Review permission scope` → `Cancel authorization` → `Review access`

**UX.md**　`Review permission scope` → `Read requested`　·　Undo / 返回　`Hide scope`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L49)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L47)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-composio) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/composio/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-databricks"></a>

## Databricks · 数据血缘追溯

**Trace a dataset upstream**　·　`Trace upstream` → `orders_raw`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png" width="49%" align="top" alt="Databricks · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png" width="49%" align="top" alt="Databricks · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png" width="100%" align="top" alt="Databricks · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png" width="100%" align="top" alt="Databricks · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-databricks)

</details>

Turn the lineage path into a versioned job trace. Preserve the original dataset revision as earlier ancestors come into view. 沿血缘逐层查任务，固定目标数据版本，返回上一层时收起更早的链路。

<details>
<summary>Try both pages · 试一试　Trace upstream</summary>

A steward investigating a sales discrepancy needs the exact raw ancestor of a cleaned table.

暖灰分区固定数据集，等宽路径逐层追溯，返回时保留版本。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Data catalogue**，按 Esc 返回，核对操作结果是否保留。

追到原始订单，查看两段作业，再回到清洗表第四版核对路径。

`Trace upstream` → `Show job path` → `Back to clean_orders · v4`

**UX.md**　`Show job path` → `28 → sales_daily`　·　Undo / 返回　`Hide job path`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L62)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L67)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-databricks) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/databricks/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-docker"></a>

## Docker · 容器镜像选择

**Select a container image**　·　`ARM64` → `sha256:1f9d`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png" width="49%" align="top" alt="Docker · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png" width="49%" align="top" alt="Docker · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png" width="100%" align="top" alt="Docker · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png" width="100%" align="top" alt="Docker · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-docker)

</details>

Inspect the architecture and digest as one pull target. Flag abbreviated digests as previews so the sample cannot be mistaken for a runnable command. 架构和摘要成对核对，切换平台后更新两者，截断摘要只用于预览。

<details>
<summary>Try both pages · 试一试　ARM64</summary>

A developer pulling a sample image for an ARM laptop needs its matching immutable digest.

深色命令区联动平台和标签，切换架构后核对复制的摘要。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Image details**，按 Esc 返回，核对操作结果是否保留。

先核对目标架构，切到 ARM64，再回 AMD64，检查摘要和命令始终对应。

`Inspect target` → `ARM64` → `AMD64`

**UX.md**　`Inspect target` → `amd64 · 7c23`　·　Undo / 返回　`Close target`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L73)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L85)

[03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-docker) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/docker/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-hashicorp"></a>

## HashiCorp · 基础设施变更审核

**Review infrastructure changes**　·　`Removals only` → `1 of 3 changes`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png" width="49%" align="top" alt="HashiCorp · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png" width="49%" align="top" alt="HashiCorp · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design.png" width="100%" align="top" alt="HashiCorp · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-design-ux.png" width="100%" align="top" alt="HashiCorp · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-hashicorp)

</details>

Keep the destructive resource name in a dedicated review line. Summarize the whole plan separately from the active filter. 单独核对将删除的资源，筛选仅删除项时依然可见整体增改删数量。

<details>
<summary>Try both pages · 试一试　Removals only</summary>

An operator needs to isolate destructive plan entries while retaining the total scope of a staging change.

产品色标识工具，文字区分增减，筛选删除项仍能看到整体变更量。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Workspace**，按 Esc 返回，核对操作结果是否保留。

只看删除项，确认资源所属环境，再回到完整计划清点三类变更。

`Removals only` → `Review removal` → `All changes`

**UX.md**　`Review removal` → `1 add · 1 edit · 1 delete`　·　Undo / 返回　`Close removal review`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L87)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L100)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/hashicorp/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mixpanel"></a>

## Mixpanel · 漏斗流失分析

**Investigate funnel drop-off**　·　`Returning` → `96 / 120`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png" width="49%" align="top" alt="Mixpanel · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png" width="49%" align="top" alt="Mixpanel · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png" width="100%" align="top" alt="Mixpanel · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png" width="100%" align="top" alt="Mixpanel · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mixpanel)

</details>

Show loss at each transition alongside overall conversion. Recalculate drop-offs from the selected cohort within the same seven days. 按漏斗相邻步骤计算流失人数，切换访客群后分母和流失值一起变化。

<details>
<summary>Try both pages · 试一试　Returning</summary>

A growth analyst needs to compare abandonment across cohorts of unequal sizes.

浅色刻度对齐漏斗步骤，切换人群后同步核对分母与时间窗。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Funnel definition**，按 Esc 返回，核对操作结果是否保留。

看流失人数，切换到回访用户，核对七天窗口和分母，再切回。

`Show drop-offs` → `Returning` → `New visitors`

**UX.md**　`Show drop-offs` → `240 before start`　·　Undo / 返回　`Hide drop-offs`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L95)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L115)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/mixpanel/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mongodb"></a>

## MongoDB · 嵌套文档浏览

**Explore nested documents**　·　`Expand item 1` → `items[1].city`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png" width="49%" align="top" alt="MongoDB · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png" width="49%" align="top" alt="MongoDB · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png" width="100%" align="top" alt="MongoDB · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png" width="100%" align="top" alt="MongoDB · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mongodb)

</details>

Switch the field path between dot syntax and JSON Pointer. Preserve the selected array position when descending into city. 在点路径与 JSON Pointer 间切换，展开数组对象后保留下标与字段名。

<details>
<summary>Try both pages · 试一试　Expand item 1</summary>

A developer needs to identify the second shipping item without accidentally addressing the first object.

浅色树形区显示字段类型，复制嵌套路径保留数组下标。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Collection**，按 Esc 返回，核对操作结果是否保留。

展开第二项，切为 JSON Pointer，收起再展开，核对数组下标和城市。

`Expand item 1` → `Use JSON Pointer` → `Use dot path` → `Collapse` → `Expand item 1`

**UX.md**　`Use JSON Pointer` → `/items/1`　·　Undo / 返回　`Use dot path`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L107)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L134)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/mongodb/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-netlify"></a>

## Netlify · 站点预览验收

**Review a site preview**　·　`Finish newer build` → `Build 42 ready`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png" width="49%" align="top" alt="Netlify · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png" width="49%" align="top" alt="Netlify · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png" width="100%" align="top" alt="Netlify · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png" width="100%" align="top" alt="Netlify · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-netlify)

</details>

Record review notes against build 41. A newer build may announce readiness but must never inherit a draft for the older preview. 验收意见绑定固定的构建 41，新构建就绪时不迁移草稿。

<details>
<summary>Try both pages · 试一试　Finish newer build</summary>

A reviewer writing feedback must keep the preview attached to the build originally inspected.

白色预览区固定构建版本，出现新构建也不替换正在验收的页面。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build context**，按 Esc 返回，核对操作结果是否保留。

先在 41 上写批注，再让 42 完成，确认原预览和批注归属后重放。

`Annotate build 41` → `Finish newer build` → `Replay build`

**UX.md**　`Annotate build 41` → `Review for #41`　·　Undo / 返回　`Hide review note`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L120)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L148)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-netlify) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/netlify/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-oracle"></a>

## Oracle · 采购单据核对

**Reconcile purchase records**　·　`Inspect mismatch` → `Receipt R-12`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png" width="49%" align="top" alt="Oracle · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png" width="49%" align="top" alt="Oracle · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design.png" width="100%" align="top" alt="Oracle · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-design-ux.png" width="100%" align="top" alt="Oracle · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-oracle)

</details>

Restrict reconciliation to rows with unequal quantities. Show the outstanding unit count beside each exception before inspecting its receipt. 只列出数量不一致的货品，带上差额再核对收货单，退出后恢复原清单。

<details>
<summary>Try both pages · 试一试　Inspect mismatch</summary>

An accounts clerk wants to reconcile a cable invoice with the quantity actually received.

暖灰分层并排核对订单、收货与发票，展开差异仍保留原值。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Source documents**，按 Esc 返回，核对操作结果是否保留。

只看例外，查看收货凭证，再关闭凭证核对缺口是否仍有四件。

`Only exceptions` → `Inspect mismatch` → `Close receipt`

**UX.md**　`Only exceptions` → `4 cables outstanding`　·　Undo / 返回　`All items`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L133)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L159)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-oracle) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/oracle/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-planetscale"></a>

## PlanetScale · 数据库分支差异检查

**Compare schema branches**　·　`Swap branches` → `DROP COLUMN`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png" width="49%" align="top" alt="PlanetScale · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png" width="49%" align="top" alt="PlanetScale · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design.png" width="100%" align="top" alt="PlanetScale · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-design-ux.png" width="100%" align="top" alt="PlanetScale · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-planetscale)

</details>

Keep an explicit before and after schema beside the diff. Reversing branches must also reverse which side would lose values. 在差异下核对源和目标字段，交换分支时列的存在状态和数据风险同时翻转。

<details>
<summary>Try both pages · 试一试　Swap branches</summary>

A schema reviewer needs to catch a change that becomes destructive when branch direction reverses.

等宽差异区固定源和目标，交换分支后对应列的增减方向翻转。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Schema notes**，按 Esc 返回，核对操作结果是否保留。

查看两侧字段，交换源与目标，解释删除风险，再恢复方向。

`Compare schemas` → `Swap branches` → `Reset branches`

**UX.md**　`Compare schemas` → `region absent`　·　Undo / 返回　`Hide schemas`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L148)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L173)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/planetscale/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-posthog"></a>

## PostHog · 会话回放定位

**Link a replay to an event**　·　`Inspect error` → `00:42 paused`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png" width="49%" align="top" alt="PostHog · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png" width="49%" align="top" alt="PostHog · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png" width="100%" align="top" alt="PostHog · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png" width="100%" align="top" alt="PostHog · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-posthog)

</details>

Bookmark playback before seeking to the error. Offer a return to the captured time without forcing replay from the beginning. 查错前记下当前时间，定位错误后仍可回到刚才的播放点。

<details>
<summary>Try both pages · 试一试　Inspect error</summary>

A researcher needs to inspect a checkout error without moving an earlier bookmark.

暖色边栏承载事件说明，定位错误后从原时间继续回放。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Recording**，按 Esc 返回，核对操作结果是否保留。

标记六秒处，定位四十二秒的错误，返回后核对标记仍属原时刻。

`Bookmark 00:06` → `Inspect error` → `Return to start`

**UX.md**　`Bookmark 00:06` → `Saved · 00:06`　·　Undo / 返回　`Clear bookmark`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L156)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L200)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-posthog) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/posthog/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-prisma"></a>

## Prisma · 数据模型关系查看

**Inspect model relations**　·　`Follow manager` → `manager.manager`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png" width="49%" align="top" alt="Prisma · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png" width="49%" align="top" alt="Prisma · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design.png" width="100%" align="top" alt="Prisma · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-design-ux.png" width="100%" align="top" alt="Prisma · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-prisma)

</details>

Label every hop by record ID and depth. A self-reference should extend the breadcrumb by one level, with a direct return to Kai. 自引用关系按深度和记录编号逐级展开，可直接回到上一级用户。

<details>
<summary>Try both pages · 试一试　Follow manager</summary>

A developer following a self-referencing manager relation needs to return by record identity.

白色卡片只展开相邻关系，自引用可逐级返回，避免无限展开。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Model fields**，按 Esc 返回，核对操作结果是否保留。

展示记录编号，向上跟随一次，再回到 Kai，确认重复模型没有混淆层级。

`Trace record IDs` → `Follow manager` → `Back to Kai`

**UX.md**　`Trace record IDs` → `Depth 1 · Kai`　·　Undo / 返回　`Hide ID path`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L165)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L214)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-prisma) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/prisma/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-sanity"></a>

## Sanity · 内容发布前预览

**Preview editorial changes**　·　`Receive late preview` → `Older response ignored`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png" width="49%" align="top" alt="Sanity · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png" width="49%" align="top" alt="Sanity · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png" width="100%" align="top" alt="Sanity · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png" width="100%" align="top" alt="Sanity · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-sanity)

</details>

Expose request order alongside the preview revision. When a stale response arrives, record the discard and retain the newer article. 用请求记录核对返回顺序，迟到的旧预览标记为已丢弃，正文仍绑定新修订。

<details>
<summary>Try both pages · 试一试　Receive late preview</summary>

An editor waiting for two previews needs to know which revision is safe to review.

深色面板标注预览修订，迟到响应不得覆盖新内容。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Document**，按 Esc 返回，核对操作结果是否保留。

模拟旧预览迟到，查看请求记录，重放并确认新版标题不回退。

`Receive late preview` → `Trace requests` → `Replay`

**UX.md**　`Trace requests` → `v18 → displayed`　·　Undo / 返回　`Close trace`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L175)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L232)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-sanity) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/sanity/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-sentry"></a>

## Sentry · 重复异常分诊

**Prioritize recurring errors**　·　`Sort by users` → `Most users first`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png" width="49%" align="top" alt="Sentry · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png" width="49%" align="top" alt="Sentry · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png" width="100%" align="top" alt="Sentry · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png" width="100%" align="top" alt="Sentry · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-sentry)

</details>

Compare frequency against reach on separate scales. Keep the active stack tied to Login even if Upload moves to the first row. 分别标出高频故障和受影响人数最多的故障，改排序时保留登录异常堆栈。

<details>
<summary>Try both pages · 试一试　Sort by users</summary>

An incident lead needs to distinguish the noisiest exception from the one affecting the most people.

紫色背景突出当前异常组，事件数和影响人数分列，排序保留堆栈归属。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Tracking window**，按 Esc 返回，核对操作结果是否保留。

比较影响范围，按用户重排，再按事件恢复，分别找出两个第一名。

`Compare impact` → `Sort by users` → `Sort by events`

**UX.md**　`Compare impact` → `Widest reach`　·　Undo / 返回　`Close impact`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L186)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L243)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-sentry) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/sentry/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-snowflake"></a>

## Snowflake · 计算用量核对

**Inspect compute usage**　·　`Inspect spike` → `May 03`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png" width="49%" align="top" alt="Snowflake · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png" width="49%" align="top" alt="Snowflake · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design.png" width="100%" align="top" alt="Snowflake · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-design-ux.png" width="100%" align="top" alt="Snowflake · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-snowflake)

</details>

Translate the whole cross-midnight interval to a single explicit offset. Keep the job ID and usage fixed while labels roll to the next date. 对整段跨日数据统一换算时区，日期随偏移更新，任务号和用量不变。

<details>
<summary>Try both pages · 试一试　Inspect spike</summary>

A warehouse analyst reconciling overnight usage needs to place a spike on the right local day.

冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Metering**，按 Esc 返回，核对操作结果是否保留。

展开跨日峰值，切到东八区再切回，核对时间变动和用量不变。

`Inspect spike` → `Use UTC+08` → `Return to UTC`

**UX.md**　`Use UTC+08` → `06:00`　·　Undo / 返回　`Return to UTC`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L208)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L262)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/snowflake/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-supabase"></a>

## Supabase · 数据库单行编辑

**Edit a database row**　·　`Reverse sort` → `Descending`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png" width="49%" align="top" alt="Supabase · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png" width="49%" align="top" alt="Supabase · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png" width="100%" align="top" alt="Supabase · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png" width="100%" align="top" alt="Supabase · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-supabase)

</details>

Review the draft against the row primary key before saving. Keep the pending value tied to #7 even when Tokyo becomes the first record. 保存前按主键核对修改，倒序后草稿仍指向 7 号记录，返回可继续编辑。

<details>
<summary>Try both pages · 试一试　Reverse sort</summary>

An administrator editing a city must keep the draft on its original row after the grid reverses.

绿色保存只作用于当前主键，表格重新排序不改变编辑对象。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Table schema**，按 Esc 返回，核对操作结果是否保留。

检查第七行草稿，倒序排列再恢复，核对待保存的城市与主键。

`Review row #7` → `Reverse sort` → `Ascending order`

**UX.md**　`Review row #7` → `Pending · #7`　·　Undo / 返回　`Edit draft`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L216)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L283)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-supabase) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/supabase/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
