[All 134 · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [Offline guide · 本地体验](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/README.md)

# Backend, Database & DevOps · 后端、数据库与运维

Each first frame is a reconstructed counterexample. Click an image to enlarge. 首图是用于说明问题的模拟反例，点击图片可放大。

## Algolia · 搜索相关性调优

[Tune search relevance](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/algolia.md) · A single ranking hides movement · 单一排序看不到排名变化

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Algolia · A single ranking hides movement](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-before.png) | ![Algolia · Boost title](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-ui.png) | ![Algolia · Moved up 2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-ux.png) |

**Try · 试一试**　`Boost title` → `Moved up 2`

深色区固定查询，浅色双列对照排名，调权时保留原基线。

## CircleCI · 偶发测试失败分析

[Review flaky test history](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/circleci.md) · Only the last result survives · 只显示重试后的结果

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![CircleCI · Only the last result survives](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-before.png) | ![CircleCI · Run again](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-ui.png) | ![CircleCI · Attempt 2 passed](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-ux.png) |

**Try · 试一试**　`Run again` → `Attempt 2 passed`

浅灰区排列历次结果，深蓝区看日志，重试通过保留失败记录。

## ClickHouse · 查询性能排查

[Inspect query performance](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/clickhouse.md) · Metric values lose their keys · 数值与查询标识分离

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![ClickHouse · Metric values lose their keys](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-before.png) | ![ClickHouse · Sort by rows](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-ui.png) | ![ClickHouse · Largest scan first](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clickhouse-ux.png) |

**Try · 试一试**　`Sort by rows` → `Largest scan first`

亮黄突出当前指标，按扫描量排序后仍用查询标识关联详情。

## Composio · 外部工具接入

[Connect an integration](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/composio.md) · No account or scope review · 授权前看不到账号与范围

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Composio · No account or scope review](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-before.png) | ![Composio · Cancel authorization](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-ui.png) | ![Composio · Disconnected](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-ux.png) |

**Try · 试一试**　`Cancel authorization` → `Disconnected`

深色面板先列目标账号与权限，蓝色连接操作取消后保持未连接。

## Databricks · 数据血缘追溯

[Trace a dataset upstream](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/databricks.md) · Lineage has no path back · 血缘关系没有返回路径

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Databricks · Lineage has no path back](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-before.png) | ![Databricks · Trace upstream](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-ui.png) | ![Databricks · orders_raw](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-ux.png) |

**Try · 试一试**　`Trace upstream` → `orders_raw`

暖灰分区固定数据集，等宽路径逐层追溯，返回时保留版本。

## Docker · 容器镜像选择

[Select a container image](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/docker.md) · Command ignores platform · 复制命令没有目标架构

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Docker · Command ignores platform](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-before.png) | ![Docker · ARM64](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-ui.png) | ![Docker · sha256:1f9d](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-ux.png) |

**Try · 试一试**　`ARM64` → `sha256:1f9d`

深色命令区联动平台和标签，切换架构后核对复制的摘要。

## HashiCorp · 基础设施变更审核

[Review infrastructure changes](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/hashicorp.md) · Counts conceal affected resources · 总数掩盖移除对象

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![HashiCorp · Counts conceal affected resources](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-before.png) | ![HashiCorp · Removals only](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-ui.png) | ![HashiCorp · 1 of 3 changes](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hashicorp-ux.png) |

**Try · 试一试**　`Removals only` → `1 of 3 changes`

产品色标识工具，文字区分增减，筛选删除项仍能看到整体变更量。

## Mixpanel · 漏斗流失分析

[Investigate funnel drop-off](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mixpanel.md) · Percentage without population · 百分比缺少人数与口径

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Mixpanel · Percentage without population](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-before.png) | ![Mixpanel · Returning](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-ui.png) | ![Mixpanel · 96 / 120](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-ux.png) |

**Try · 试一试**　`Returning` → `96 / 120`

浅色刻度对齐漏斗步骤，切换人群后同步核对分母与时间窗。

## MongoDB · 嵌套文档浏览

[Explore nested documents](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mongodb.md) · Nested values are flattened · 展开后数组下标丢失

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![MongoDB · Nested values are flattened](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-before.png) | ![MongoDB · Expand item 1](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-ui.png) | ![MongoDB · items(1).city](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-ux.png) |

**Try · 试一试**　`Expand item 1` → `items[1].city`

浅色树形区显示字段类型，复制嵌套路径保留数组下标。

## Netlify · 站点预览验收

[Review a site preview](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/netlify.md) · Preview tracks the newest build · 预览被新构建替换

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Netlify · Preview tracks the newest build](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-before.png) | ![Netlify · Finish newer build](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-ui.png) | ![Netlify · Build 42 ready](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-ux.png) |

**Try · 试一试**　`Finish newer build` → `Build 42 ready`

白色预览区固定构建版本，出现新构建也不替换正在验收的页面。

## Oracle · 采购单据核对

[Reconcile purchase records](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/oracle.md) · Values are split across tabs · 不同单据需要来回切换

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Oracle · Values are split across tabs](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-before.png) | ![Oracle · Inspect mismatch](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-ui.png) | ![Oracle · Receipt R-12](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oracle-ux.png) |

**Try · 试一试**　`Inspect mismatch` → `Receipt R-12`

暖灰分层并排核对订单、收货与发票，展开差异仍保留原值。

## PlanetScale · 数据库分支差异检查

[Compare schema branches](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/planetscale.md) · No direction for a schema change · 缺少源分支和目标分支

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![PlanetScale · No direction for a schema change](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-before.png) | ![PlanetScale · Swap branches](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-ui.png) | ![PlanetScale · DROP COLUMN](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/planetscale-ux.png) |

**Try · 试一试**　`Swap branches` → `DROP COLUMN`

等宽差异区固定源和目标，交换分支后对应列的增减方向翻转。

## PostHog · 会话回放定位

[Link a replay to an event](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/posthog.md) · An event opens outside playback · 查看事件脱离回放位置

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![PostHog · An event opens outside playback](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-before.png) | ![PostHog · Inspect error](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-ui.png) | ![PostHog · 00:42 paused](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-ux.png) |

**Try · 试一试**　`Inspect error` → `00:42 paused`

暖色边栏承载事件说明，定位错误后从原时间继续回放。

## Prisma · 数据模型关系查看

[Inspect model relations](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/prisma.md) · Relations hide traversal history · 关联视图不保留上级对象

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Prisma · Relations hide traversal history](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-before.png) | ![Prisma · Follow manager](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-ui.png) | ![Prisma · manager.manager](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/prisma-ux.png) |

**Try · 试一试**　`Follow manager` → `manager.manager`

白色卡片只展开相邻关系，自引用可逐级返回，避免无限展开。

## Sanity · 内容发布前预览

[Preview editorial changes](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/sanity.md) · Preview has no revision label · 预览未标注修订版本

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Sanity · Preview has no revision label](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-before.png) | ![Sanity · Receive late preview](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-ui.png) | ![Sanity · Older response ignored](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-ux.png) |

**Try · 试一试**　`Receive late preview` → `Older response ignored`

深色面板标注预览修订，迟到响应不得覆盖新内容。

## Sentry · 重复异常分诊

[Prioritize recurring errors](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/sentry.md) · Event count hides user impact · 事件数无法代表受影响人数

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Sentry · Event count hides user impact](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-before.png) | ![Sentry · Sort by users](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-ui.png) | ![Sentry · Most users first](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-ux.png) |

**Try · 试一试**　`Sort by users` → `Most users first`

紫色背景突出当前异常组，事件数和影响人数分列，排序保留堆栈归属。

## Snowflake · 计算用量核对

[Inspect compute usage](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/snowflake.md) · Usage total hides the spike · 汇总用量掩盖短期峰值

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Snowflake · Usage total hides the spike](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-before.png) | ![Snowflake · Inspect spike](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-ui.png) | ![Snowflake · May 03](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/snowflake-ux.png) |

**Try · 试一试**　`Inspect spike` → `May 03`

冷灰分区按时间对齐用量，跨日峰值展开时标明日期和时区。

## Supabase · 数据库单行编辑

[Edit a database row](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/supabase.md) · One save for the entire grid · 整表保存可能误改其他行

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Supabase · One save for the entire grid](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-before.png) | ![Supabase · Reverse sort](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-ui.png) | ![Supabase · Descending](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-ux.png) |

**Try · 试一试**　`Reverse sort` → `Descending`

绿色保存只作用于当前主键，表格重新排序不改变编辑对象。

[Back to all categories · 返回分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
