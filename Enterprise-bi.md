[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Operations · 业务后台

# BI · Drillthrough · 指标下钻与返回

> 六月哪个区域的累计延迟最大？展示明细如何得到这个结果，再回到六月。

<a name="pair"></a>

**Same step · 截图节点**　Open June → West

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png" width="49%" align="top" alt="BI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png" width="49%" align="top" alt="BI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design.png" width="100%" align="top" alt="BI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/bi/design-ux.png" width="100%" align="top" alt="BI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

A sum and share reconcile the region with the month. 显示 5 + 4 + 3 的来源及全月分母。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/bi/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **BI**

June → West → Back to regions → May

June West contributes 12 of 24 late days. Returning keeps June selected. Switching months clears the prior check mark.

## Decision · 设计取舍

A pie share alone loses order-level evidence. Show the filtered sum, contributing orders and all-region denominator. Mark the last inspected bar on return.

切换月份后清除上次区域标识。下钻保留月份并列出明细加总。返回原月份继续核对，避免把总延迟天数读成订单数。

## Sources and scope · 来源与边界

[Power BI · Drillthrough](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-drillthrough)

Drillthrough carries a selected context to a detail page. The fixture sums late days across distinct late orders in a month.

报表管理员配置指标口径与数据范围。服务端按授权计算分母和明细。无权、无采样与真实零值需要独立显示。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
