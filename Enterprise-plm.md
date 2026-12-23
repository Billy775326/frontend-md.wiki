[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Operations · 业务后台

# PLM · Engineering change · 物料清单版本评审

> 说明支架下的紧固件改动，提交给评审人。车间接下来按哪个版本装配？

<a name="pair"></a>

**Same step · 截图节点**　Choose Changed parts

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png" width="49%" align="top" alt="PLM · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png" width="49%" align="top" alt="PLM · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png" width="100%" align="top" alt="PLM · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png" width="100%" align="top" alt="PLM · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

Both additions retain parent 20 and live revision B. 两个增量仍能追溯到父项 20。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **PLM**

Changed parts → Review change → Compare again → Review change → Request approval

ECO-32 waits for approval. The quantities are each 4 → 6, two additional bolts and two additional washers. B remains live.

## Decision · 设计取舍

A flat list of changed SKUs loses the affected parent. Keep path 20 visible when filtering and separate requesting review from applying C.

只看变化时保留部件路径，旧值与新值并排，额外列出增量。返回后恢复筛选，送审回执明确生产仍使用 B。

## Sources and scope · 来源与边界

[Odoo · Engineering change orders](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/plm/manage_changes/engineering_change_orders.rst)

Engineering change orders can compare a revised bill of materials with the current version. Verification and application can be separate stages.

研发管理员配置评审与发布权限。正式应用需检查基线版本、生效日、替代料和在制工单。并发改版时重新比较。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
