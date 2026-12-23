[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Operations · 业务后台

# CRM · Duplicate review · 重复线索甄别

> 同一家公司来了三条线索。整理重复联系，指出保留了谁的跟进记录，谁仍是独立联系人。

<a name="pair"></a>

**Same step · 截图节点**　Select L-42 as the candidate

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design.png" width="49%" align="top" alt="CRM · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux.png" width="49%" align="top" alt="CRM · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design.png" width="100%" align="top" alt="CRM · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/crm/design-ux.png" width="100%" align="top" alt="CRM · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

Identity fields line up and name the surviving owner. 逐字段核对邮箱与保留的负责人。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/crm/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **CRM**

Review merge on L-43 → select L-42 → Review merge → Cancel merge → Review merge → Merge two leads

L-17 keeps Jo and two activities. L-43 remains separate. If users cite the domain alone as evidence, revisit the comparison.

## Decision · 设计取舍

Do not select every same-domain lead by default. Compare the mailbox and owner separately, show which activity moves and require a distinct confirmation of the surviving ID.

只匹配公司域名时保留两人。切换候选后同步更新匹配依据。合并前可取消，合并后提示哪些记录保留，不提供虚假撤销。

## Sources and scope · 来源与边界

[Odoo · Similar leads](https://github.com/odoo/documentation/blob/19.0/content/applications/sales/crm/pipeline/merge_similar.rst)

The reference prioritizes the older of two comparable leads. Shared company domains can describe different people. This sample allows one predefined pair.

销售管理员定义重复识别规则与合并权限。实际系统应按记录版本复核双方，检查关联商机和隐私范围，保留合并映射。共享邮箱需另行核验。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
