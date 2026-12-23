[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise) / Operations · 业务后台

# QMS · Incoming inspection · 来料抽检与隔离

> 用第三件的读数判断这批轴该如何处理。说明 10.05 毫米和 10.08 毫米的区别。

<a name="pair"></a>

**Same step · 截图节点**　Check sample 03 at 10.08 mm

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png" width="49%" align="top" alt="QMS · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png" width="49%" align="top" alt="QMS · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png" width="100%" align="top" alt="QMS · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png" width="100%" align="top" alt="QMS · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

The gauge and text locate a 0.03 mm upper-limit breach. 标出超上限 0.03 毫米。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/example.js)

## Try the workflow · 试走路径

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code> → **QMS**

Try 10.05 → Check measurement → Correct reading → enter 10.08 → Check measurement → Record inspection

QI-09 holds S-41 for review. Both 9.95 and 10.05 pass. A missing reading must not be interpreted as a zero measurement.

## Decision · 设计取舍

Rejecting every outlier as bad input would hide valid defects. Validate syntax first. Show the signed direction against the nearest limit and let the inspector record the outlier.

空值、格式错误和超差分开处理。规格边界计合格，允许更正未提交的测量值，登记后只记录检验结论，不能直接放行。

## Sources and scope · 来源与边界

[ERPNext · Quality inspection](https://docs.frappe.io/erpnext/quality-inspection)

Numeric quality checks can use minimum and maximum readings. This study holds a lot for review when any sampled piece is outside the inclusive range.

质检管理员维护抽样方案、量具和公差版本。生产环境校核量具有效期与单位。更正已提交数据应追加记录并保留原值。

Local simulation with fictional data. 本地演示使用虚构数据，尚未经过真实用户验证。

[← All workflows · 返回企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)
