**Drill to detail · 图表明细下钻**

What changes when an analyst adjusts the page size? · 分析师调整明细页大小后哪些状态会改变？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Business Intelligence (BI) · 商业智能

**Role · 岗位**　Analyst · 分析师　　**Design language · 设计语言**　Drilldown table · 下钻表格

<a name="pair"></a>

**Same action · 同一步操作**　Change page size · 切换每页条数

<a name="pair-bi"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-en.png" width="49%" align="top" alt="Drill to detail · 图表明细下钻 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux-en.png" width="49%" align="top" alt="Drill to detail · 图表明细下钻 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-en.png" width="100%" align="top" alt="Drill to detail · 图表明细下钻 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux-en.png" width="100%" align="top" alt="Drill to detail · 图表明细下钻 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-bi)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Keep the revenue and row count above a paged invoice table with region and page size controls. · 收入和记录数位于发票表上方，区域与每页条数控制明细范围。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Retain the filter and announce the page reset. · 保留过滤条件，提示返回第一页。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#bi` · Drill to detail · 图表明细下钻

**Try it · 试一试**　Start on page two, change to four rows, then filter to East. Verify four rows and a total of 130 USD. · 从第二页切到每页四条，再筛选 East，核对四条记录合计 130 美元。

Clear the region and restore the original page size or select Reset. 清除区域并恢复原页大小，也可重置。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Return to an item · 原位返回](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/return.md)　Keep chart filters above drill-down rows and reset the page when page size changes. Returning to the chart must restore its filter scope.

下钻沿用图表筛选，改页容量回首页，退出保留图表范围。

- **Chart context · 图表上下文**　Return focus to the originating chart after closing. · 关闭后焦点回到发起图表，保留其过滤状态。

- **Pagination · 分页重算**　Announce the first-page return and retain filter tags through reload. · 播报已回到第一页，重载时保留过滤标签以便核对。

- **Data controls · 明细操作**　Explain each unavailable action near its control. · 分别解释下载与复制的不可用原因，避免以为数据为空。

## See also · 参见

[Question alerts · 查询提醒](https://github.com/Billy775326/frontend-md/wiki/Enterprise-met)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Apache Superset · 52aab027](https://github.com/apache/superset/tree/52aab02771d89f73f9f73beff8f95a5009ea7ce4) · [File change · 文件变更 2026-05-12](https://github.com/apache/superset/commit/a77fec68d405227f2dfceb176b0285d946fdfbec) · [Reference · 项目参考](https://github.com/apache/superset)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/demo.js)
