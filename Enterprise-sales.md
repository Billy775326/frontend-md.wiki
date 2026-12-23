[Gallery · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [Index · 查找案例](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

[CRM](https://github.com/Billy775326/frontend-md/wiki/Gallery-workflow-CRM) / Sales operations · 销售运营

# CRM / Lead sync failures · 线索同步失败

> Which failed sync can a sales operator retry? · 销售运营人员能重试哪条同步记录？

**Role · 岗位**　Sales operations · 销售运营　　**Design language · 设计语言**　Log inspector · 日志检查器

**Same action · 同一步操作**　Inspect the retry condition · 检查重试条件

<a name="pair"></a>

<a name="pair-sales"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png" width="49%" align="top" alt="Lead sync failures · 线索同步失败 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png" width="49%" align="top" alt="Lead sync failures · 线索同步失败 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design.png" width="100%" align="top" alt="Lead sync failures · 线索同步失败 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/sales/design-ux.png" width="100%" align="top" alt="Lead sync failures · 线索同步失败 · DESIGN.md + UX.md"></picture>

[↑ Back · 回到缩略图](#user-content-pair-sales)

</details>

**DESIGN.md**　Inspect a failure below its log row, correct the source region and retry locally. · 在日志行下方查看失败原因，修正来源区域后本地重试。

**DESIGN.md + UX.md**　Separate the failure reason from technical details and gate retries. · 分离原因和技术详情，限制重复重试。

**Try it · 试一试**　Compare eu_1 with EU. Retry only after correcting the region and check the log state. · 对比 eu_1 和 EU，修正区域后重试并核对日志状态。

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#sales` · Lead sync failures · 线索同步失败

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/sales/demo.js)

## Reference project · 参考项目

[Frappe CRM · 2679242e](https://github.com/frappe/crm/tree/2679242e6b247cab25c26adb6057c5ed77d39201) · [File change · 文件变更 2026-11-30](https://github.com/frappe/crm/commit/c3ec5ab68a74338ad77048639cec0215bc29b974) · [Reference · 项目参考](https://github.com/frappe/crm/tree/2679242e6b247cab25c26adb6057c5ed77d39201)

**More in CRM · 同类案例**　[Merge opportunities · 商机合并向导](https://github.com/Billy775326/frontend-md/wiki/Enterprise-crm)
