[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Backend, Database & DevOps · 后端、数据库与运维

<a name="examples"></a>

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

The first frame illustrates a fictional problem. Open any image to enlarge it. 首图是模拟反例，点击图片可放大。

## Algolia · 搜索相关性调优

**Tune search relevance**

A single ranking hides movement · 单一排序看不到排名变化

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Algolia · A single ranking hides movement](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-before.png) | ![Algolia · Boost title](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-ui.png) | ![Algolia · Moved up 2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-ux.png) |

**Try · 试一试**　`Boost title` → `Moved up 2`

Pin a query above paired rankings. Mark moved results with their old and new ranks.

深色区固定查询，浅色双列对照排名，调权时保留原基线。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-algolia) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## CircleCI · 偶发测试失败分析

**Review flaky test history**

Only the last result survives · 只显示重试后的结果

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![CircleCI · Only the last result survives](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-before.png) | ![CircleCI · Run again](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-ui.png) | ![CircleCI · Attempt 2 passed](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-ux.png) |

**Try · 试一试**　`Run again` → `Attempt 2 passed`

Line up attempts by commit and expose the selected failure output below.

浅灰区排列历次结果，深蓝区看日志，重试通过保留失败记录。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-circleci) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## ClickHouse · 查询性能排查

**Inspect query performance**

Metric values lose their keys · 数值与查询标识分离

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![ClickHouse · Metric values lose their keys](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-before.png) | ![ClickHouse · Sort by rows](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-ui.png) | ![ClickHouse · Largest scan first](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-ux.png) |

**Try · 试一试**　`Sort by rows` → `Largest scan first`

Highlight one selected metric. Align execution time, scanned rows and query ID for comparison.

亮黄突出当前指标，按扫描量排序后仍用查询标识关联详情。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-clickhouse) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Composio · 外部工具接入

**Connect an integration**

No account or scope review · 授权前看不到账号与范围

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Composio · No account or scope review](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-before.png) | ![Composio · Cancel authorization](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-ui.png) | ![Composio · Disconnected](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-ux.png) |

**Try · 试一试**　`Cancel authorization` → `Disconnected`

Show the destination account and requested capabilities before connection. Keep a test action beside the confirmed account.

深色面板先列目标账号与权限，蓝色连接操作取消后保持未连接。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-composio) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Databricks · 数据血缘追溯

**Trace a dataset upstream**

Lineage has no path back · 血缘关系没有返回路径

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Databricks · Lineage has no path back](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-before.png) | ![Databricks · Trace upstream](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-ui.png) | ![Databricks · orders_raw](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-ux.png) |

**Try · 试一试**　`Trace upstream` → `orders_raw`

Keep the selected dataset in a fixed header and let people step through upstream jobs with a path back.

暖灰分区固定数据集，等宽路径逐层追溯，返回时保留版本。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-databricks) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Docker · 容器镜像选择

**Select a container image**

Command ignores platform · 复制命令没有目标架构

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Docker · Command ignores platform](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-before.png) | ![Docker · ARM64](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-ui.png) | ![Docker · sha256:1f9d](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-ux.png) |

**Try · 试一试**　`ARM64` → `sha256:1f9d`

Pair platform and tag selectors with a command preview containing the resolved digest.

深色命令区联动平台和标签，切换架构后核对复制的摘要。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-docker) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## HashiCorp · 基础设施变更审核

**Review infrastructure changes**

Counts conceal affected resources · 总数掩盖移除对象

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![HashiCorp · Counts conceal affected resources](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-before.png) | ![HashiCorp · Removals only](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-ui.png) | ![HashiCorp · 1 of 3 changes](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-ux.png) |

**Try · 试一试**　`Removals only` → `1 of 3 changes`

Show environment and affected resources above the plan. Use text and symbols for additions and removals.

产品色标识工具，文字区分增减，筛选删除项仍能看到整体变更量。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Mixpanel · 漏斗流失分析

**Investigate funnel drop-off**

Percentage without population · 百分比缺少人数与口径

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Mixpanel · Percentage without population](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-before.png) | ![Mixpanel · Returning](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-ui.png) | ![Mixpanel · 96 / 120](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-ux.png) |

**Try · 试一试**　`Returning` → `96 / 120`

Put cohort controls over aligned funnel steps. Selecting a drop reveals its denominator and time window.

浅色刻度对齐漏斗步骤，切换人群后同步核对分母与时间窗。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## MongoDB · 嵌套文档浏览

**Explore nested documents**

Nested values are flattened · 展开后数组下标丢失

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![MongoDB · Nested values are flattened](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-before.png) | ![MongoDB · Expand item 1](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-ui.png) | ![MongoDB · items(1).city](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-ux.png) |

**Try · 试一试**　`Expand item 1` → `items[1].city`

Show a collapsible field tree with type labels and a copyable path at the current node.

浅色树形区显示字段类型，复制嵌套路径保留数组下标。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Netlify · 站点预览验收

**Review a site preview**

Preview tracks the newest build · 预览被新构建替换

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Netlify · Preview tracks the newest build](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-before.png) | ![Netlify · Finish newer build](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-ui.png) | ![Netlify · Build 42 ready](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-ux.png) |

**Try · 试一试**　`Finish newer build` → `Build 42 ready`

Show a preview and its build status together. Open the selected preview in a separate tab with its version visible.

白色预览区固定构建版本，出现新构建也不替换正在验收的页面。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-netlify) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Oracle · 采购单据核对

**Reconcile purchase records**

Values are split across tabs · 不同单据需要来回切换

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Oracle · Values are split across tabs](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-before.png) | ![Oracle · Inspect mismatch](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-ui.png) | ![Oracle · Receipt R-12](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-ux.png) |

**Try · 试一试**　`Inspect mismatch` → `Receipt R-12`

Align order, receipt and invoice values. Expand a mismatch in place with its source document.

暖灰分层并排核对订单、收货与发票，展开差异仍保留原值。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-oracle) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## PlanetScale · 数据库分支差异检查

**Compare schema branches**

No direction for a schema change · 缺少源分支和目标分支

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![PlanetScale · No direction for a schema change](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-before.png) | ![PlanetScale · Swap branches](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-ui.png) | ![PlanetScale · DROP COLUMN](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-ux.png) |

**Try · 试一试**　`Swap branches` → `DROP COLUMN`

Keep source and target pinned above a schema diff. Group changed columns under their table.

等宽差异区固定源和目标，交换分支后对应列的增减方向翻转。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## PostHog · 会话回放定位

**Link a replay to an event**

An event opens outside playback · 查看事件脱离回放位置

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![PostHog · An event opens outside playback](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-before.png) | ![PostHog · Inspect error](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-ui.png) | ![PostHog · 00:42 paused](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-ux.png) |

**Try · 试一试**　`Inspect error` → `00:42 paused`

Keep illustration outside the replay. Link timeline markers to an event list with precise times.

暖色边栏承载事件说明，定位错误后从原时间继续回放。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-posthog) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Prisma · 数据模型关系查看

**Inspect model relations**

Relations hide traversal history · 关联视图不保留上级对象

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Prisma · Relations hide traversal history](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-before.png) | ![Prisma · Follow manager](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-ui.png) | ![Prisma · manager.manager](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-ux.png) |

**Try · 试一试**　`Follow manager` → `manager.manager`

Show a selected model with its immediate relations. Follow a relation to the matching field and retain a breadcrumb.

白色卡片只展开相邻关系，自引用可逐级返回，避免无限展开。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-prisma) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Sanity · 内容发布前预览

**Preview editorial changes**

Preview has no revision label · 预览未标注修订版本

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Sanity · Preview has no revision label](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-before.png) | ![Sanity · Receive late preview](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-ui.png) | ![Sanity · Older response ignored](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-ux.png) |

**Try · 试一试**　`Receive late preview` → `Older response ignored`

Pair editable fields with a preview. Mark the revision rendered in the preview and indicate pending changes.

深色面板标注预览修订，迟到响应不得覆盖新内容。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-sanity) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Sentry · 重复异常分诊

**Prioritize recurring errors**

Event count hides user impact · 事件数无法代表受影响人数

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Sentry · Event count hides user impact](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-before.png) | ![Sentry · Sort by users](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-ui.png) | ![Sentry · Most users first](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-ux.png) |

**Try · 试一试**　`Sort by users` → `Most users first`

Use emphasis for the active error group. Keep affected users and event counts in separate columns with a sample stack below.

紫色背景突出当前异常组，事件数和影响人数分列，排序保留堆栈归属。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-sentry) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Snowflake · 计算用量核对

**Inspect compute usage**

Usage total hides the spike · 汇总用量掩盖短期峰值

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Snowflake · Usage total hides the spike](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-before.png) | ![Snowflake · Inspect spike](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-ui.png) | ![Snowflake · May 03](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-ux.png) |

**Try · 试一试**　`Inspect spike` → `May 03`

Align usage intervals with warehouse names. Let a selected interval reveal contributing queries and units.

冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Supabase · 数据库单行编辑

**Edit a database row**

One save for the entire grid · 整表保存可能误改其他行

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Supabase · One save for the entire grid](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-before.png) | ![Supabase · Reverse sort](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-ui.png) | ![Supabase · Descending](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-ux.png) |

**Try · 试一试**　`Reverse sort` → `Descending`

Open a row editor with a pinned primary key and a diff of changed fields. Use one save action for that record.

绿色保存只作用于当前主键，表格重新排序不改变编辑对象。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-supabase) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
