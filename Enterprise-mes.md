[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　Odoo · Manufacturing order · 制造单排程与生产](https://github.com/Billy775326/frontend-md/wiki/Enterprise-make)

# MES / KTG MES · Production feedback · 生产报工审核

> Which controls belong to reporting and which belong to review?　报工员和审核人在什么状态下可以操作？

[scott1978/ktg-mes-ui · b6b128f4](https://github.com/scott1978/ktg-mes-ui/tree/b6b128f4eb11d98f16f10c6302c8818bad51b30d) · [File change · 文件变更 2022-11-05](https://github.com/scott1978/ktg-mes-ui/commit/8f625fd283fcc71d631d97e2fd3751b4d100dbfd) · [Project reference · 项目参考](https://github.com/scott1978/ktg-mes)

**Reading order · 阅读顺序**　Keep workstation and order in the list. Group the two editable counts beneath the read-only total in the report dialog.　清单定位工作站与工单，在报工窗口将两个可编辑数量与只读合计放在一起。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png" width="49%" align="top" alt="KTG MES · Production feedback · 生产报工审核 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png" width="49%" align="top" alt="KTG MES · Production feedback · 生产报工审核 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design.png" width="100%" align="top" alt="KTG MES · Production feedback · 生产报工审核 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/mes/design-ux.png" width="100%" align="top" alt="KTG MES · Production feedback · 生产报工审核 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Report list　报工清单

The row actions for editing and removal are gated by PREPARE.　行内修改、删除入口检查 PREPARE 状态。

[index.vue · L112–163](https://github.com/scott1978/ktg-mes-ui/blob/b6b128f4eb11d98f16f10c6302c8818bad51b30d/src/views/mes/pro/feedback/index.vue#L112-L163)　`PREPARE`

### Output quantities　合格与不合格

The total is read-only. The two quality counts are editable controls.　报工总数为只读，合格和不合格数量分开录入。

[index.vue · L175–249](https://github.com/scott1978/ktg-mes-ui/blob/b6b128f4eb11d98f16f10c6302c8818bad51b30d/src/views/mes/pro/feedback/index.vue#L175-L249)　`workorderCode` `taskCode` `quantityFeedback` `quantityQualified` `quantityUnquanlified`

### Review actions　提交与审核

Save and submit require preparation outside view mode. Review checks approval state and record identity.　准备状态且非查看模式可保存提交，审核动作检查审批中状态和记录标识。

[index.vue · L285–289](https://github.com/scott1978/ktg-mes-ui/blob/b6b128f4eb11d98f16f10c6302c8818bad51b30d/src/views/mes/pro/feedback/index.vue#L285-L289)　`PREPARE` `APPROVING` `recordId`

## UX proposals · 体验建议

**Report list　报工清单**　Place deletion away from routine editing and retain the selected workstation after closing.　删除与常用修改分开，关闭窗口后保留工作站定位。

**Output quantities　合格与不合格**　Keep the total visible during input and flag the operand needing correction.　录入时就近显示合计，异常直接定位到有问题的分项。

**Review actions　提交与审核**　Separate reporting and review actions by state and reload the status before a retry.　按状态切换报工与审核操作，重试前先读取最新状态，防止重复提交。

**Verify in source · 源码复核**　Locate the read-only total and identify the status and ID checks for review.　找出只读合计与审核入口的状态和记录标识条件。

**Scope · 边界**　This historical UI snapshot cannot establish current server permissions or machine output.　此处采用历史前端快照，无法据此判断现行服务端权限或设备产量。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/mes/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　Odoo · Manufacturing order · 制造单排程与生产](https://github.com/Billy775326/frontend-md/wiki/Enterprise-make)
