[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　Odoo · Merge opportunities · 商机合并向导](https://github.com/Billy775326/frontend-md/wiki/Enterprise-crm)

# CRM / Frappe CRM · Lead sync failures · 线索同步失败

> Which failed sync can a sales operator retry?　销售运营人员能重试哪条同步记录？

[frappe/crm · 2679242e](https://github.com/frappe/crm/tree/2679242e6b247cab25c26adb6057c5ed77d39201) · [File change · 文件变更 2026-11-30](https://github.com/frappe/crm/commit/c3ec5ab68a74338ad77048639cec0215bc29b974) · [Project reference · 项目参考](https://github.com/frappe/crm/tree/2679242e6b247cab25c26adb6057c5ed77d39201)

**Reading order · 阅读顺序**　Move from source-filtered logs to the selected failure and retry result.　从按来源过滤的列表进入失败详情，再确认重试结果。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png" width="49%" align="top" alt="Frappe CRM · Lead sync failures · 线索同步失败 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png" width="49%" align="top" alt="Frappe CRM · Lead sync failures · 线索同步失败 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png" width="100%" align="top" alt="Frappe CRM · Lead sync failures · 线索同步失败 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png" width="100%" align="top" alt="Frappe CRM · Lead sync failures · 线索同步失败 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Source　同步来源

Log loading is scoped to the selected source.　日志按来源加载。

[FailureLogs.vue · L101–119](https://github.com/frappe/crm/blob/2679242e6b247cab25c26adb6057c5ed77d39201/frontend/src/components/Settings/LeadSyncing/FailureLogs.vue#L101-L119)　`source` `lead_data` `traceback` `type`

### Failure　失败详情

Retry visibility checks method availability and sync state.　重试入口检查方法可用性与同步状态。

[FailureLogs.vue · L2–52](https://github.com/frappe/crm/blob/2679242e6b247cab25c26adb6057c5ed77d39201/frontend/src/components/Settings/LeadSyncing/FailureLogs.vue#L2-L52)　`selectedLog` `retrySync` `Synced` `traceback`

### Retry　重试结果

Retry has distinct success and error callbacks.　重试分别处理成功与错误。

[FailureLogs.vue · L121–145](https://github.com/frappe/crm/blob/2679242e6b247cab25c26adb6057c5ed77d39201/frontend/src/components/Settings/LeadSyncing/FailureLogs.vue#L121-L145)　`retry_sync` `onSuccess` `onError`

## UX proposals · 体验建议

**Source　同步来源**　Keep the source and failure type visible after navigation.　进入详情后保留来源和失败类型。

**Failure　失败详情**　Show the reason first and restrict sensitive technical details.　优先显示原因，限制敏感技术详情的展示。

**Retry　重试结果**　Refresh the selected log before enabling another attempt.　再次允许重试前先刷新该日志状态。

**Verify in source · 源码复核**　Locate the synced exclusion and the error callback.　定位已同步排除条件和错误回调。

**Scope · 边界**　No lead payload or traceback is reproduced.　未复制真实线索内容或错误堆栈。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　Odoo · Merge opportunities · 商机合并向导](https://github.com/Billy775326/frontend-md/wiki/Enterprise-crm)
