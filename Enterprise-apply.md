[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　芋道 Yudao · Task decisions · 审批退回与拒绝](https://github.com/Billy775326/frontend-md/wiki/Enterprise-oa)

# OA / 芋道 Yudao · Leave workflow · 请假发起与修订

> Does editing a request launch another approval?　修改申请是否会重新发起流程？

[yudaocode/yudao-ui-admin-vue3 · 96de5789](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67) · [File change · 文件变更 2026-12-22](https://github.com/yudaocode/yudao-ui-admin-vue3/commit/e197572cfff29c73502c73f89cb764d5db0abf2e) · [Project reference · 项目参考](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67)

**Reading order · 阅读顺序**　Compare the original and revised request before following the submission branch.　沿表单校验、发起选人和编辑差异查看两种提交路径。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design.png" width="49%" align="top" alt="芋道 Yudao · Leave workflow · 请假发起与修订 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux.png" width="49%" align="top" alt="芋道 Yudao · Leave workflow · 请假发起与修订 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design.png" width="100%" align="top" alt="芋道 Yudao · Leave workflow · 请假发起与修订 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/apply/design-ux.png" width="100%" align="top" alt="芋道 Yudao · Leave workflow · 请假发起与修订 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Request　日期校验

Start and end are required. Original values are retained for editing.　起止时间必填，编辑保留原始值。

[index.vue · L36–52](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/bpm/oa/leave/create/index.vue#L36-L52)　`isUpdate` `startTime` `endTime` `originalData`

### Start　发起选人

The create branch handles initiator-selected approvers.　创建分支处理发起人自选审批人。

[index.vue · L70–96](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/bpm/oa/leave/create/index.vue#L70-L96)　`startUserSelectAssignees` `createLeave`

### Revise　差异保存

Editing sends the ID and changed fields before returning.　编辑发送编号与变更字段，成功后返回。

[index.vue · L104–123](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/bpm/oa/leave/create/index.vue#L104-L123)　`originalData` `updateLeave` `back`

## UX proposals · 体验建议

**Request　日期校验**　Keep the original interval visible during revision.　修订时保留原时段供核对。

**Start　发起选人**　Locate the node with an empty reviewer selection.　缺审批人时定位到具体节点。

**Revise　差异保存**　Label the action as saving changes and show a short difference summary.　按钮标注保存修改，提交前列出变更项。

**Verify in source · 源码复核**　Compare the create payload with the update payload.　对照创建与编辑请求载荷。

**Scope · 边界**　Server-side workflow routing requires separate verification.　后端是否重新路由需单独核实。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/apply/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　芋道 Yudao · Task decisions · 审批退回与拒绝](https://github.com/Billy775326/frontend-md/wiki/Enterprise-oa)
