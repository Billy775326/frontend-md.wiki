[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Operations · 业务后台

# SCM · Delay scenarios · 缺料交期推演

> 试算加急运输能挽回哪张订单。向主管提交方案，并说明还有谁会晚收到货。

<a name="pair"></a>

**Same step · 截图节点**　Select Express for R-88

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png" width="49%" align="top" alt="SCM · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png" width="49%" align="top" alt="SCM · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png" width="100%" align="top" alt="SCM · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png" width="100%" align="top" alt="SCM · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

One late order remains visible beside the recovered order. 加急后仍晚一天的订单单独标明。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **SCM**

Express → Review scenario → Edit scenario → Review scenario → Submit proposal

SC-14 forecasts June 16. SO-18 is one day late and SO-21 is on time. Both original promises remain.

## Decision · 设计取舍

Moving the forecast into the promise cell would erase the basis of comparison. Recalculate each delay while retaining both original dates.

标准运输与加急共用承诺日期。切换时同时更新到料、可交付日期和逐单影响。提交只生成待审方案，不修改客户约定。

## Sources and scope · 来源与边界

[Dynamics 365 · Delays](https://learn.microsoft.com/en-us/dynamics365/supply-chain/master-planning/delays)

Planning can calculate delays from supply dates and lead times. This example fixes assembly at two calendar days and compares two transport assumptions.

计划管理员配置交期日历。真实排产要重新检查物料、运力与节假日，保留原计划版本。不可承诺时标记无法计算的原因。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
