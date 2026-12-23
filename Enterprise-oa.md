[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　芋道 Yudao · Leave workflow · 请假发起与修订](https://github.com/Billy775326/frontend-md/wiki/Enterprise-apply)

# OA / 芋道 Yudao · Task decisions · 审批退回与拒绝

> How does a reviewer send work back to a specific step?　审批人如何把任务退回到指定节点？

[yudaocode/yudao-ui-admin-vue3 · 96de5789](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67) · [File change · 文件变更 2026-12-22](https://github.com/yudaocode/yudao-ui-admin-vue3/commit/9f79968fe6d00e8c3b0f5be3e762a3f99150dc6e) · [Project reference · 项目参考](https://doc.iocoder.cn/bpm/task-todo-done/)

**Reading order · 阅读顺序**　Read the work queue first. Distinguish the return target and reason from the rejection action on the detail page.　先在待办清单定位流程摘要与发起人，再在详情页区分退回的目标节点、理由和拒绝动作。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png" width="49%" align="top" alt="芋道 Yudao · Task decisions · 审批退回与拒绝 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png" width="49%" align="top" alt="芋道 Yudao · Task decisions · 审批退回与拒绝 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design.png" width="100%" align="top" alt="芋道 Yudao · Task decisions · 审批退回与拒绝 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/oa/design-ux.png" width="100%" align="top" alt="芋道 Yudao · Task decisions · 审批退回与拒绝 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Task queue　待办定位

The approval list exposes process context, initiator and time before handling.　待办展示流程信息、发起人和时间，提供办理入口。

[index.vue · L205–250](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/bpm/task/todo/index.vue#L205-L250)　`processInstance` `startUser` `createTime`

### Return task　退回节点

Return carries a target task definition and a reason.　退回请求带有目标节点标识和退回理由。

[operation-button.vue · L575–595](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/bpm/process-instance/detail/modules/operation-button.vue#L575-L595)　`targetTaskDefinitionKey` `returnReason`

### Reject task　拒绝审批

Rejection calls a separate operation with revision information.　拒绝使用独立操作，传递修订信息。

[operation-button.vue · L420–432](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/bpm/process-instance/detail/modules/operation-button.vue#L420-L432)　`rejectTask` `revisionId`

## UX proposals · 体验建议

**Task queue　待办定位**　Retain the current filters and row when returning from task detail.　办理后恢复筛选与行位置，移出待办时明确下一条任务。

**Return task　退回节点**　Show the destination in the final action. Keep the reason if the target changes.　确认动作显示目标节点，节点失效时保留理由并重新选择。

**Reject task　拒绝审批**　Separate rejection from return and name its process consequence before submission.　将拒绝与退回分开，提交前说明拒绝对当前流程的影响。

**Verify in source · 源码复核**　Identify the return target and show which handler performs rejection.　指出退回目标字段与拒绝处理函数，确认两条路径各自的参数。

**Scope · 边界**　Actual routing and eligible nodes depend on the deployed process model.　可退回节点、拒绝后的具体路由取决于已部署流程模型。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/oa/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　芋道 Yudao · Leave workflow · 请假发起与修订](https://github.com/Billy775326/frontend-md/wiki/Enterprise-apply)
