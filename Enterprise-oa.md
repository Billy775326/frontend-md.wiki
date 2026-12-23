[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Operations · 业务后台

# OA · Return for revision · 串行审批与退回

> 活动申请只有报价，请让申请人补齐材料。看看现在由谁处理，财务是否已经收到待办。

<a name="pair"></a>

**Same step · 截图节点**　Add an agenda request to the revision note

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png" width="49%" align="top" alt="OA · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png" width="49%" align="top" alt="OA · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png" width="100%" align="top" alt="OA · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png" width="100%" align="top" alt="OA · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

The helper appends one request and identifies the next recipient. 快捷补充意见并说明下一位处理人。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **OA**

Type Check date. → Add agenda request (or write a note) → Preview return → Edit note → Preview return → Return to Lin

OA-116 returns to Lin with the full note. Verify that Finance still reads Not started. Ask the lead to explain how this differs from final refusal.

## Decision · 设计取舍

Avoid a generic reject icon next to the request title. Let the reviewer add an agenda request to their existing note and check the actual recipient before returning it.

缺少议程时允许附加具体要求，已有意见不能被覆盖。预览时显示申请人和财务节点的后果。空白退回定位到意见框。

## Sources and scope · 来源与边界

[Power Automate · Sequential approvals](https://learn.microsoft.com/en-us/power-automate/sequential-modern-approvals)

Sequential approvals distinguish stages and decisions. Returning an incomplete request to its author is a local extension with a review screen.

流程管理员配置审批顺序与必交附件。真实系统应对当前节点、审批代理和请求版本二次校验。撤回与退回分别保留历史。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
