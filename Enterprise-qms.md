[Gallery · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [Index · 查找案例](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

[QMS](https://github.com/Billy775326/frontend-md/wiki/Gallery-workflow-QMS) / Inspector · 质检员

# QMS / Inspection criteria · 质检判定规则

> How can an inspector distinguish a missing reading from a failed measurement? · 质检员怎样区分漏填读数和测量超限？

**Role · 岗位**　Inspector · 质检员　　**Design language · 设计语言**　Measurement sheet · 测量记录表

**Same action · 同一步操作**　Check missing readings · 检查缺失读数

<a name="pair"></a>

<a name="pair-qms"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png" width="49%" align="top" alt="Inspection criteria · 质检判定规则 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png" width="49%" align="top" alt="Inspection criteria · 质检判定规则 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design.png" width="100%" align="top" alt="Inspection criteria · 质检判定规则 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/qms/design-ux.png" width="100%" align="top" alt="Inspection criteria · 质检判定规则 · DESIGN.md + UX.md"></picture>

[↑ Back · 回到缩略图](#user-content-pair-qms)

</details>

**DESIGN.md**　Keep the specification and unit visible above the two readings. Review before recording a decision. · 在两个读数上方展示规格与单位，检查后再记录判定。

**DESIGN.md + UX.md**　Identify blank inputs before evaluating the inclusive limits. · 判定上下界前先定位缺失值。

**Try it · 试一试**　Leave B blank, then enter 10.2. Record and undo. Try 10.3 to compare the out-of-range result. · 先留空 B，再填 10.2，记录并撤销。试填 10.3 比较超限结果。

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#qms` · Inspection criteria · 质检判定规则

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/qms/demo.js)

## Reference project · 参考项目

[ERPNext · fc7d31b2](https://github.com/frappe/erpnext/tree/fc7d31b2946d8ea1de6681c01f6b3935e05abdf3) · [File change · 文件变更 2026-12-15](https://github.com/frappe/erpnext/commit/a0630a896a3804c585bba488d9c027c72cae0b40) · [Reference · 项目参考](https://docs.frappe.io/erpnext/quality-inspection)

**More in QMS · 同类案例**　[Quality action · 纠正与预防措施](https://github.com/Billy775326/frontend-md/wiki/Enterprise-quality)
