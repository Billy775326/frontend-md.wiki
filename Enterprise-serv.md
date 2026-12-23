[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　

# ITSM / GLPI · Ticket priority · 服务工单优先级

> How do urgency and impact change priority?　紧急度与影响范围如何影响优先级？

[glpi-project/glpi · 20ca650b](https://github.com/glpi-project/glpi/tree/20ca650b17d57e38abb5e5f9a818634c09bb74f4) · [File change · 文件变更 2026-12-03](https://github.com/glpi-project/glpi/commit/d8865c45048e47ea4a9f042aeb90ecfc1eb880f3) · [Project reference · 项目参考](https://github.com/glpi-project/glpi/tree/20ca650b17d57e38abb5e5f9a818634c09bb74f4)

**Reading order · 阅读顺序**　Read the two input selectors and the resulting priority as a group.　将两个输入与优先级结果放在同一区域核对。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design.png" width="49%" align="top" alt="GLPI · Ticket priority · 服务工单优先级 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux.png" width="49%" align="top" alt="GLPI · Ticket priority · 服务工单优先级 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design.png" width="100%" align="top" alt="GLPI · Ticket priority · 服务工单优先级 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/serv/design-ux.png" width="100%" align="top" alt="GLPI · Ticket priority · 服务工单优先级 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Urgency　紧急度

The template checks mandatory and read-only settings for urgency.　模板分别检查紧急度必填与只读条件。

[priority_matrix.html.twig · L38–60](https://github.com/glpi-project/glpi/blob/20ca650b17d57e38abb5e5f9a818634c09bb74f4/templates/components/itilobject/fields/priority_matrix.html.twig#L38-L60)　`urgency` `isMandatoryField` `isReadonlyField`

### Impact　影响范围

Impact has its own field settings.　影响范围有独立字段约束。

[priority_matrix.html.twig · L64–86](https://github.com/glpi-project/glpi/blob/20ca650b17d57e38abb5e5f9a818634c09bb74f4/templates/components/itilobject/fields/priority_matrix.html.twig#L64-L86)　`impact` `isMandatoryField` `isReadonlyField`

### Priority　联动计算

A selector change requests priority and updates the result.　改变输入后请求优先级并更新控件。

[priority_matrix.html.twig · L118–135](https://github.com/glpi-project/glpi/blob/20ca650b17d57e38abb5e5f9a818634c09bb74f4/templates/components/itilobject/fields/priority_matrix.html.twig#L118-L135)　`urgency` `impact` `priority` `getJson`

## UX proposals · 体验建议

**Urgency　紧急度**　Explain when the ticket template locks urgency.　锁定时说明工单模板限制。

**Impact　影响范围**　Clarify who is affected separately from time pressure.　单独说明受影响对象，避免与时效混淆。

**Priority　联动计算**　Ignore stale responses after rapid changes and keep errors visible.　连续修改时忽略过期返回，请求失败保留提示。

**Verify in source · 源码复核**　Trace both selectors into the priority request.　核对优先级请求的两个输入。

**Scope · 边界**　The view does not define an organization’s calculation matrix.　视图无法确定组织的计算矩阵。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/serv/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。
