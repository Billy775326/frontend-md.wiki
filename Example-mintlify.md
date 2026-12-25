**Mintlify · 接口文档试用**

**Try an API example**　Keep the request limit outside the language switch. Update the displayed parameter and active language snippet from the same value. 文档参数与代码示例共用同一数值，切换编程语言时保留已选条数。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　把一个限定返回数量的请求改写为 Python。怎样确认两种语言请求的记录数相同？

<a name="example-mintlify"></a>

**Same action · 同一步操作**　`Python` → `client.list`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png" width="49%" align="top" alt="Mintlify · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png" width="49%" align="top" alt="Mintlify · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png" width="100%" align="top" alt="Mintlify · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png" width="100%" align="top" alt="Mintlify · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mintlify)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **List documents**
>
> Fetch a page of documents with the client library of your choice.

**Base example · 基础示例**　`Python` → `client.list`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
GET /documents
JavaScript
Python
Parameters
limit · integer
25 documents
client.list(limit=25)
Example request · No network connection
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mintlify/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mintlify-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L95)

**Visual reference · 视觉参考**　An atmospheric introduction transitions to dense technical documentation.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　密集文档并列参数与示例，切换语言时保留已填参数。

**Same action · 同一步操作**　`Python` → `client.list`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Client
Python
Method
GET
Path
/documents
Limit to 10
limit · GET /documents
GET /documents
JavaScript
Python
Parameters
limit · integer
25 documents
client.list(limit=25)
Example request · No network connection
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/mintlify/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mintlify-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L108)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An integrator porting a request to Python needs the same result limit in both snippets.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mintlify`

Reset before each trial. Keep the steps within a trial together. Open **Request fields** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Request fields**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　限制为十条，切到 Python，回 JavaScript，核对参数后恢复默认。

`Limit to 10` → `Python` → `JavaScript` → `Restore 25`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L71)

**Separate trial · 重置后另试**

**UX.md**　`Limit to 10` → `10 documents`　·　Undo / 返回　`Restore 25`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Restore 25
limit · GET /documents
GET /documents
JavaScript
Python
Parameters
limit · integer
10 documents
await api.list({ limit: 10 })
Example request · No network connection
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Switching views · 同级视图切换](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/tabs.md)　Switch code languages inside the parameter example. If a binding lacks an option, keep the entered value and identify the unsupported parameter.

语言切换限于示例，不支持的参数保留输入并说明。

Keep parameter definitions beside an editable example and response. Preserve inputs when changing code languages.

**Trade-off · 取舍**　Opening a separate sandbox loses the documentation context.

**Check in your project · 项目验收**　Change the language with a custom parameter and verify the new snippet carries it across.

**Study prompt · 用户验证**　For SDK samples keep parameters independent of syntax. Compare the request bodies for unexpected default changes.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Loom](https://github.com/Billy775326/frontend-md/wiki/Example-loom) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-mintlify) · [monday.com →](https://github.com/Billy775326/frontend-md/wiki/Example-monday)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/mintlify.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L549) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-mintlify)
