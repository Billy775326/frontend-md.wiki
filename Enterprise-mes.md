[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Field · 现场作业

# MES · Production reporting · 工序报工

> 上班次报了 48 件，其中 1 件不合格。本次合格 20 件，毛刺 2 件。记录后向交班人说明还剩多少。

<a name="pair"></a>

**Same step · 截图节点**　20 good, 2 rejected, Burr selected

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png" width="49%" align="top" alt="MES · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png" width="49%" align="top" alt="MES · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png" width="100%" align="top" alt="MES · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png" width="100%" align="top" alt="MES · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

A live projection distinguishes processed and accepted totals. 录入中区分累计加工与合格数。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **MES**

Review output → choose Burr → Review output → Correct counts → Review output → Record once

RP-71 reports 70 processed, 67 good, 3 rejected and 10 left. Reject a display that permits 70 to be mistaken for accepted output.

## Decision · 设计取舍

A single completion percentage hides rejected units. Show the recorded batch first and project the unsaved change separately. Require a reason for any reject count above zero.

在同一工位对照已报和预计累计值。超出剩余 32 件时阻止复核，缺少原因时保留输入并定位到原因框。返回修正后使用最新数字。

## Sources and scope · 来源与边界

[Dynamics 365 · Production floor execution](https://learn.microsoft.com/en-us/dynamics365/supply-chain/production-control/production-floor-execution-use)

Shop floor workers can report job progress. This example defines completion by processed pieces, including rejects, and fixes the batch size at 80.

工艺管理员维护不良原因与工序计数规则。接入设备后按工单、工序和报工编号确认写入，掉线后先查询。返工和质量放行独立处理。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
