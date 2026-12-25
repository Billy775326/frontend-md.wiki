**Clay · 数据补全预览**

**Preview data enrichment**　Separate missing values from conflicts before applying supplier data. Focus on the conflicting city without discarding the new headcount. 用冲突筛选只看两个不同的城市，保留原城市后仍可核对补齐的人数。

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　供应商给出了不同城市和新的团队规模。只留下可信的两项信息，说明各自来自哪里。

<a name="example-clay"></a>

**Same action · 同一步操作**　`Keep original city` → `City preserved`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png" width="49%" align="top" alt="Clay · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png" width="49%" align="top" alt="Clay · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png" width="100%" align="top" alt="Clay · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png" width="100%" align="top" alt="Clay · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-clay)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Enrich company records**
>
> Review how provider data will change an existing company record.

**Base example · 基础示例**　`Keep original city` → `City preserved`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Field | Existing | Supplier
City | Porto | Lisbon
Team size | — | 32
City preserved · Porto
Team size · 32 added
Review again
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/clay/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clay-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L20)

**Visual reference · 视觉参考**　Rounded headings, saturated feature cards and playful illustrations distinguish inputs on white.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　彩色卡标记来源，原值与候选并排，只拒绝冲突字段。

**Same action · 同一步操作**　`Keep original city` → `City preserved`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Conflicts only
Field | Existing | Supplier
City | Porto | Lisbon
Team size | — | 32
Rejected suggestion → retained city
Lisbon
Porto
City preserved · Porto
Team size · 32 added
Review again
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/clay/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clay-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L12)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A data steward wants to retain a trusted city while accepting new company information.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#clay`

Reset before each trial. Keep the steps within a trial together. Open **Merge policy** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Merge policy**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　只看冲突，保留原城市，再次审阅，核对团队规模没有被丢弃。

`Conflicts only` → `Keep original city` → `Review again`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L10)

**Separate trial · 重置后另试**

**UX.md**　`Conflicts only` → `1 conflict`　·　Undo / 返回　`All fields`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
All fields
1 conflict
Field | Existing | Supplier
City | Porto | Lisbon
Keep original city
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Attach accept to each source-value pair. When fields depend on each other, preview the combined address before committing any part.

按字段采纳来源值，地址等关联字段整组核对。

Give each provider a distinct source card. Show proposed additions beside original values before applying them.

**Trade-off · 取舍**　Automatic overwrite makes conflicting sources impossible to inspect.

**Check in your project · 项目验收**　Return two conflicting values for one field and keep the original without rejecting other additions.

**Study prompt · 用户验证**　In contact deduplication attribute each field to a source. Ask which supplier value survived and which was declined.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Airtable](https://github.com/Billy775326/frontend-md/wiki/Example-airtable) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#user-content-example-clay) · [Dribbble →](https://github.com/Billy775326/frontend-md/wiki/Example-dribbble)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/clay.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L621) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-clay)
