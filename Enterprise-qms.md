[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　ERPNext · Quality action · 纠正与预防措施](https://github.com/Billy775326/frontend-md/wiki/Enterprise-quality)

# QMS / ERPNext · Inspection criteria · 质检判定规则

> Which inspection decisions are manual and which are calculated?　哪些检验结果由人工指定，哪些自动判定？

[frappe/erpnext · fc7d31b2](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3) · [File change · 文件变更 2026-12-15](https://github.com/frappe/erpnext/commit/a0630a896a3804c585bba488d9c027c72cae0b40) · [Project reference · 项目参考](https://docs.frappe.io/erpnext/quality-inspection)

**Reading order · 阅读顺序**　Separate the inspection reference, specification readings and document decision.　分层显示检验来源、每项读数和整单判定，区分人工覆盖的范围。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png" width="49%" align="top" alt="ERPNext · Inspection criteria · 质检判定规则 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png" width="49%" align="top" alt="ERPNext · Inspection criteria · 质检判定规则 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png" width="100%" align="top" alt="ERPNext · Inspection criteria · 质检判定规则 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png" width="100%" align="top" alt="ERPNext · Inspection criteria · 质检判定规则 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Inspection　检验来源

Inspection type, reference and sample size belong to the inspection.　检验类型、来源单据与抽样量属于检验单。

[quality_inspection.json · L69–140](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/stock/doctype/quality_inspection/quality_inspection.json#L69-L140)　`inspection_type` `reference_type` `reference_name` `item_code` `sample_size`

### Decision scope　判定层级

Manual checks apply separately to rows and the document. A rejected row affects automatic document status.　行和整单分别检查人工判定开关，拒绝行影响整单自动判定。

[quality_inspection.py · L387–404](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/stock/doctype/quality_inspection/quality_inspection.py#L387-L404)　`manual_inspection` `formula_based_criteria` `readings` `Rejected`

### Numeric limits　数值边界

The range check requires a nonblank reading and uses inclusive limits.　区间判断至少需要一个非空读数，包含上下界。

[quality_inspection.py · L447–473](https://github.com/frappe/erpnext/blob/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3/erpnext/stock/doctype/quality_inspection/quality_inspection.py#L447-L473)　`has_reading` `min_value` `max_value` `parse_float`

## UX proposals · 体验建议

**Inspection　检验来源**　Keep the source beside the item before entering readings.　开始录入时同时展示来源单据与物料，减少跨单误录。

**Decision scope　判定层级**　Label the scope of each override and link the summary to the rejected rows.　分别标出行级和整单人工覆盖，汇总可定位到拒绝行。

**Numeric limits　数值边界**　Distinguish missing readings from values outside the interval.　分别提示缺读数与超出范围，保留原输入。

**Verify in source · 源码复核**　Locate both manual switches and explain the all-blank case.　定位两层人工判断与全空读数的判定分支。

**Scope · 边界**　No thresholds, lots or disposition outcomes are supplied.　未提供质检阈值、批次或处置结论。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　ERPNext · Quality action · 纠正与预防措施](https://github.com/Billy775326/frontend-md/wiki/Enterprise-quality)
