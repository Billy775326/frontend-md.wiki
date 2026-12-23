[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　Metabase · Question alerts · 查询提醒](https://github.com/Billy775326/frontend-md/wiki/Enterprise-met)

# BI / Apache Superset · Drill to detail · 图表明细下钻

> What changes when an analyst adjusts the page size?　分析师调整明细页大小后哪些状态会改变？

[apache/superset · 52aab027](https://github.com/apache/superset/tree/52aab02771d89f73f9f73beff8f95a5009ea7ce4) · [File change · 文件变更 2026-05-12](https://github.com/apache/superset/commit/a77fec68d405227f2dfceb176b0285d946fdfbec) · [Project reference · 项目参考](https://github.com/apache/superset)

**Reading order · 阅读顺序**　Keep chart context in the modal header and filter tags above the paged results.　图表上下文留在弹窗标题，过滤标签位于分页结果上方。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png" width="49%" align="top" alt="Apache Superset · Drill to detail · 图表明细下钻 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png" width="49%" align="top" alt="Apache Superset · Drill to detail · 图表明细下钻 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png" width="100%" align="top" alt="Apache Superset · Drill to detail · 图表明细下钻 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png" width="100%" align="top" alt="Apache Superset · Drill to detail · 图表明细下钻 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Chart context　图表上下文

The detail modal restricts dismissal via the backdrop.　明细弹窗限制点击遮罩关闭。

[DrillDetailModal.tsx · L138–165](https://github.com/apache/superset/blob/52aab02771d89f73f9f73beff8f95a5009ea7ce4/superset-frontend/src/components/Chart/DrillDetail/DrillDetailModal.tsx#L138-L165)　`maskClosable`

### Pagination　分页重算

Page size changes clear cached pages and restart at index zero. Error and empty states differ.　切换页大小会清除分页缓存并返回第一页，错误与空结果分开处理。

[DrillDetailPane.tsx · L374–451](https://github.com/apache/superset/blob/52aab02771d89f73f9f73beff8f95a5009ea7ce4/superset-frontend/src/components/Chart/DrillDetail/DrillDetailPane.tsx#L374-L451)　`responseError` `resultsPage` `setPageSize` `setResultsPages` `setPageIndex`

### Data controls　明细操作

Download and clipboard controls have distinct conditions.　下载和复制分别检查可用条件。

[DrillDetailTableControls.tsx · L113–175](https://github.com/apache/superset/blob/52aab02771d89f73f9f73beff8f95a5009ea7ce4/superset-frontend/src/components/Chart/DrillDetail/DrillDetailTableControls.tsx#L113-L175)　`filterTags` `totalCount` `canDownload` `copyEnabled`

## UX proposals · 体验建议

**Chart context　图表上下文**　Return focus to the originating chart after closing.　关闭后焦点回到发起图表，保留其过滤状态。

**Pagination　分页重算**　Announce the first-page return and retain filter tags through reload.　播报已回到第一页，重载时保留过滤标签以便核对。

**Data controls　明细操作**　Explain each unavailable action near its control.　分别解释下载与复制的不可用原因，避免以为数据为空。

**Verify in source · 源码复核**　Identify the cache reset and the separate copy and download gates.　定位分页缓存清空、复制与下载的独立条件。

**Scope · 边界**　No dashboard, query results or measured latency is included.　未接入实际仪表盘、查询结果或延迟指标。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　Metabase · Question alerts · 查询提醒](https://github.com/Billy775326/frontend-md/wiki/Enterprise-met)
