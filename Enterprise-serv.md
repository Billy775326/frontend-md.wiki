**Ticket priority · 服务工单优先级**

How do urgency and impact change priority? · 紧急度与影响范围如何影响优先级？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　IT Service Management (ITSM) · IT 服务管理

**Role · 岗位**　Service agent · 服务台专员　　**Design language · 设计语言**　Linked selectors · 联动选择器

<a name="pair"></a>

**Same action · 同一步操作**　Change impact · 调整影响范围

<a name="pair-serv"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-en.png" width="49%" align="top" alt="Ticket priority · 服务工单优先级 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux-en.png" width="49%" align="top" alt="Ticket priority · 服务工单优先级 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-en.png" width="100%" align="top" alt="Ticket priority · 服务工单优先级 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux-en.png" width="100%" align="top" alt="Ticket priority · 服务工单优先级 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-serv)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Read the two input selectors and the resulting priority as a group. · 将两个输入与优先级结果放在同一区域核对。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Show the example matrix used to calculate priority. · 显示演示优先级矩阵，方便核对联动结果。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#serv` · Ticket priority · 服务工单优先级

**Try it · 试一试**　Switch impact to team, then urgency to urgent. Check the example matrix and record P1. · 切至团队影响，再选紧急，对照示例矩阵登记 P1。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Keep urgency and impact as the two matrix axes. If policy allows a manual override, record that choice separately from the calculated priority.

紧急度与影响面对应矩阵两轴，人工覆盖单列记录。

- **Urgency · 紧急度**　Explain when the ticket template locks urgency. · 锁定时说明工单模板限制。

- **Impact · 影响范围**　Clarify who is affected separately from time pressure. · 单独说明受影响对象，避免与时效混淆。

- **Priority · 联动计算**　Ignore stale responses after rapid changes and keep errors visible. · 连续修改时忽略过期返回，请求失败保留提示。

## See also · 参见

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[GLPI · 20ca650b](https://github.com/glpi-project/glpi/tree/20ca650b17d57e38abb5e5f9a818634c09bb74f4) · [File change · 文件变更 2026-12-03](https://github.com/glpi-project/glpi/commit/d8865c45048e47ea4a9f042aeb90ecfc1eb880f3) · [Reference · 项目参考](https://github.com/glpi-project/glpi/tree/20ca650b17d57e38abb5e5f9a818634c09bb74f4)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/demo.js)
