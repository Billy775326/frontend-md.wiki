[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Field · 现场作业

# WMS · Short picking · 库位扫描与短拣

> 订单需要八件，现场只有六件。先试相邻库位，再按货架标签登记。下一位同事还需处理什么？

<a name="pair"></a>

**Same step · 截图节点**　Verify A-12 and enter 6 EA

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png" width="49%" align="top" alt="WMS · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png" width="49%" align="top" alt="WMS · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design.png" width="100%" align="top" alt="WMS · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/wms/design-ux.png" width="100%" align="top" alt="WMS · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

The two-unit remainder updates before confirmation. 确认前显示待重分配的两件。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/wms/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **WMS**

Enter A-11 → correct to A-12 → enter 6 → Check count → Recount → Check count → Confirm short pick

SP-18 records six picked and two outstanding. Repeat with 0 and 8. A wrong bin must never reach quantity entry.

## Decision · 设计取舍

Keep expected and counted units separate. Provide empty and full shortcuts that only populate the field. A recount changes the draft before a short pick is confirmed.

错误库位不接受数量。核对库位后聚焦数量框，空位快捷操作填零，重新扫码清除旧数。缺口交给后续拣货，不能把整单标记为完成。

## Sources and scope · 来源与边界

[Dynamics 365 · Short pick reallocation](https://learn.microsoft.com/en-us/dynamics365/supply-chain/warehousing/tasks/set-up-short-picking-item-reallocation)

Short picking can trigger a configured reallocation policy. This example requests a second pick for any shortage without changing source inventory.

仓库主管配置短拣原因、波次及重新分配策略。真实手持终端需验证扫码枪回车、离线队列和重复扫码。按工作行和操作编号去重。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
