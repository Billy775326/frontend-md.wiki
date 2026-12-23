[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　ERPNext · Inspection criteria · 质检判定规则](https://github.com/Billy775326/frontend-md/wiki/Enterprise-qms)

# QMS / ERPNext · Quality action · 纠正与预防措施

> Where is a corrective action linked to its review?　纠正措施怎样关联评审？

[frappe/erpnext · fc7d31b2](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3) · [File change · 文件变更 2026-10-05](https://github.com/frappe/erpnext/commit/09d5b6e50682b04c96ea98f1a2d2795b4b67d7e9) · [Project reference · 项目参考](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3)

**Reading order · 阅读顺序**　Connect the quality goal to action type, resolutions and review.　从质量目标追踪措施类型、解决记录和评审。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design.png" width="49%" align="top" alt="ERPNext · Quality action · 纠正与预防措施 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux.png" width="49%" align="top" alt="ERPNext · Quality action · 纠正与预防措施 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design.png" width="100%" align="top" alt="ERPNext · Quality action · 纠正与预防措施 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/quality/design-ux.png" width="100%" align="top" alt="ERPNext · Quality action · 纠正与预防措施 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Context　目标与程序

The action references a goal and procedure.　措施包含质量目标与程序引用。

[quality_action.json · L25–47](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/quality_management/doctype/quality_action/quality_action.json#L25-L47)　`goal` `date` `procedure`

### Action　措施类型

Status is read-only and the action type is required.　状态只读，纠正或预防类型必填。

[quality_action.json · L49–66](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/quality_management/doctype/quality_action/quality_action.json#L49-L66)　`status` `read_only` `corrective_preventive`

### Resolution　处理与评审

Resolution rows, review and feedback have separate fields.　解决记录表与评审、反馈分别关联。

[quality_action.json · L77–94](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/quality_management/doctype/quality_action/quality_action.json#L77-L94)　`resolutions` `review` `feedback`

## UX proposals · 体验建议

**Context　目标与程序**　Show the linked procedure beside the goal.　将关联程序放在目标旁便于核对。

**Action　措施类型**　Distinguish the required choice from computed status.　把必选类型与只读状态分组。

**Resolution　处理与评审**　Link each reference without losing unsaved edits.　打开评审时保留未保存的解决记录。

**Verify in source · 源码复核**　Identify the required type and read-only status.　找出必填类型和只读状态的定义。

**Scope · 边界**　The schema alone does not explain closure automation.　字段定义无法解释自动关闭规则。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/quality/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/quality/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/quality/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/quality/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　ERPNext · Inspection criteria · 质检判定规则](https://github.com/Billy775326/frontend-md/wiki/Enterprise-qms)
