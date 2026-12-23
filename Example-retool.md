[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Retool · 仪表盘数据绑定

**Bind data to a dashboard**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/retool-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/retool/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L123)

[![Retool · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png)

**Visual reference · 视觉参考**　Charcoal and bone panels with ruled grids provide strong boundaries between tools and output.

## DESIGN.md + UX.md

Inspect the proposed city mapping by record. Line up both address values and keep the name column stable for verification. 逐行对照居住和账单城市，切换字段后突出映射结果，姓名列不参与修改。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/retool-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/retool/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L163)

[![Retool · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#retool`

Choose a version and reset before each action. Open **Schema** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Schema**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pair a field list with a live table preview. Highlight the column affected by a binding and display sample values.

深浅面板并排展示字段与表格预览，映射时标出受影响列。

**Trade-off · 取舍**　A detached configuration wizard hides mapping mistakes until the end.

**Check in your project · 项目验收**　Map two similar fields, change one and confirm only its preview column changes.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/retool.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L277) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Replit](https://github.com/Billy775326/frontend-md/wiki/Example-replit) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Storybook →](https://github.com/Billy775326/frontend-md/wiki/Example-storybook)
