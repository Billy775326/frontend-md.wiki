**Retool · 仪表盘数据绑定**

**Bind data to a dashboard**　Inspect the proposed city mapping by record. Line up both address values and keep the name column stable for verification. 逐行对照居住和账单城市，切换字段后突出映射结果，姓名列不参与修改。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　假设把地址来源改成开票地址，两位客户各会显示哪个城市？原数据已经改变了吗？

<a name="example-retool"></a>

**Same action · 同一步操作**　`Billing city` → `Lyon`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png" width="49%" align="top" alt="Retool · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png" width="49%" align="top" alt="Retool · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png" width="100%" align="top" alt="Retool · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png" width="100%" align="top" alt="Retool · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-retool)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Bind customer fields**
>
> Map a source field to the city column in a customer table.

**Base example · 基础示例**　`Billing city` → `Lyon`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
City column
Home city
Billing city
Sample source · accounts
Live preview
Name | City
Lina | Lyon
Arun | Rome
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/retool/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/retool-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L123)

**Visual reference · 视觉参考**　Charcoal and bone panels with ruled grids provide strong boundaries between tools and output.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深浅面板并排展示字段与表格预览，映射时标出受影响列。

**Same action · 同一步操作**　`Billing city` → `Lyon`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Compare city fields
Billing city
City column
Home city
Billing city
Sample source · accounts
Live preview
Name | City
Lina | Lyon
Arun | Rome
Source
Billing city
Rows affected
2
Writes
0
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/retool/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/retool-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L163)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An operations builder wants to preview the scope of replacing a home address mapping with a billing field.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#retool`

Reset before each trial. Keep the steps within a trial together. Open **Schema** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Schema**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切到开票城市，比较两行映射，再切回家庭城市核对原值。

`Billing city` → `Compare city fields` → `Home city`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L109)

**Separate trial · 重置后另试**

**UX.md**　`Compare city fields` → `Paris → Lyon`　·　Undo / 返回　`Show mapped table`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Show mapped table
Home city
Home city
Billing city
Name | Home → Billing | Mapped
Lina | Paris → Lyon | Paris
Arun | Milan → Rome | Milan
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Selection and detail · 选中与详情](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/inspector.md)　Keep the mapping selection facing the highlighted preview column. For a bulk rename, show all collisions before applying the first mapping.

映射与目标列同步高亮，批改前先列重名冲突。

Pair a field list with a live table preview. Highlight the column affected by a binding and display sample values.

**Trade-off · 取舍**　A detached configuration wizard hides mapping mistakes until the end.

**Check in your project · 项目验收**　Map two similar fields, change one and confirm only its preview column changes.

**Study prompt · 用户验证**　For a payroll export preview affected columns before writing. Check whether operators think the source records changed.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Replit](https://github.com/Billy775326/frontend-md/wiki/Example-replit) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-retool) · [Storybook →](https://github.com/Billy775326/frontend-md/wiki/Example-storybook)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/retool.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L277) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-retool)
