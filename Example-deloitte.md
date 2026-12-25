**Deloitte · 行业顾问匹配**

**Find an industry specialist**　Carry the selected service path into the inquiry. Let the visitor reopen the routing summary without clearing the topic draft. 咨询草稿中可回看行业、地区和服务的分派路径，不覆盖已填主题。

[Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　北部能源客户想咨询运营业务。开始填表再返回，哪些条件决定它会转给谁？

<a name="example-deloitte"></a>

**Same action · 同一步操作**　`Start inquiry` → `Inquiry draft`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png" width="49%" align="top" alt="Deloitte · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png" width="49%" align="top" alt="Deloitte · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png" width="100%" align="top" alt="Deloitte · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png" width="100%" align="top" alt="Deloitte · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-deloitte)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Find a specialist**
>
> Route a request to the operations team in the right region.

**Base example · 基础示例**　`Start inquiry` → `Inquiry draft`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Industry · Energy
Region · North
Service · Operations
Inquiry draft · Energy operations
Topic · Regional capacity review
Back to matches
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/deloitte/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deloitte-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L1)

**Visual reference · 视觉参考**　Charcoal navigation, image overlays and a restrained sans ladder separate service areas.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色导航逐层选择行业与地区，咨询表沿用已选服务，返回保留筛选。

**Same action · 同一步操作**　`Start inquiry` → `Inquiry draft`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Energy
North
Operations
Check routing
Industry · Energy
Region · North
Service · Operations
Inquiry draft · Energy operations
Topic · Regional capacity review
Back to matches
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/deloitte/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deloitte-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An energy client wants to route an inquiry to the right regional team without re-entering the service.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#deloitte`

Reset before each trial. Keep the steps within a trial together. Open **Engagement** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Engagement**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　确认路由，开始咨询，返回匹配页复核行业、地区和服务。

`Check routing` → `Start inquiry` → `Back to matches`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/enterprise.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Check routing` → `Energy → North`　·　Undo / 返回　`Close routing`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close routing
Energy → North → Operations
Industry · Energy
Region · North
Service · Operations
North
Regional operations team
North office
Start inquiry
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Carry the dark service trail into the inquiry form. Recheck regional eligibility when a visitor changes industry halfway through.

咨询沿用服务路径，换行业后复核地区资格。

Narrow by industry, service and region. Keep the chosen practice visible when opening an inquiry form.

**Trade-off · 取舍**　A global inquiry form makes people repeat the context they already selected.

**Check in your project · 项目验收**　Choose a regional practice and return from the form. The same filters and practice remain selected.

**Study prompt · 用户验证**　For a referral portal keep destination distinct from submission. Ask who would receive the inquiry and whether it was sent.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise#user-content-example-deloitte) · [McKinsey →](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/enterprise/deloitte.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L989) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-deloitte)
