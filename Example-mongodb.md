**MongoDB · 嵌套文档浏览**

**Explore nested documents**　Switch the field path between dot syntax and JSON Pointer. Preserve the selected array position when descending into city. 在点路径与 JSON Pointer 间切换，展开数组对象后保留下标与字段名。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　取第二个订单项目中的城市。换一种路径写法后怎样证明仍指向同一个值？

<a name="example-mongodb"></a>

**Same action · 同一步操作**　`Expand item 1` → `items[1].city`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png" width="49%" align="top" alt="MongoDB · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png" width="49%" align="top" alt="MongoDB · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png" width="100%" align="top" alt="MongoDB · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png" width="100%" align="top" alt="MongoDB · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mongodb)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Document explorer**
>
> Inspect the structure of a nested order document.

**Base example · 基础示例**　`Expand item 1` → `items[1].city`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
order_190
items  Array[2]
  [0]  Object
  [1]  Object
Collapse
Selected path
items[1].city
“Oslo”
String
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mongodb/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mongodb-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L107)

**Visual reference · 视觉参考**　Deep teal and green accents give way to white documentation surfaces for dense text.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅色树形区显示字段类型，复制嵌套路径保留数组下标。

**Same action · 同一步操作**　`Expand item 1` → `items[1].city`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
order_190
items[1]
city
Use JSON Pointer
items[1].city
order_190
items  Array[2]
  [0]  Object
  [1]  Object
Collapse
Selected path
items[1].city
“Oslo”
String
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/mongodb/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mongodb-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L134)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A developer needs to identify the second shipping item without accidentally addressing the first object.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mongodb`

Reset before each trial. Keep the steps within a trial together. Open **Collection** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Collection**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　展开第二项，切为 JSON Pointer，收起再展开，核对数组下标和城市。

`Expand item 1` → `Use JSON Pointer` → `Use dot path` → `Collapse` → `Expand item 1`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L75)

**Separate trial · 重置后另试**

**UX.md**　`Use JSON Pointer` → `/items/1`　·　Undo / 返回　`Use dot path`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Use dot path
/items/1
order_190
items  Array[2]
  [0]  Object
  [1]  Object
Expand item 1
Select a nested field to inspect its type.
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Place copy on the selected tree node with its array index. For a query across all elements, offer a distinct wildcard path.

节点复制保留下标，全数组查询另给通配路径。

Show a collapsible field tree with type labels and a copyable path at the current node.

**Trade-off · 取舍**　Flattening arrays into columns loses nesting and index context.

**Check in your project · 项目验收**　Open the second array element and copy a child path. Its index survives.

**Study prompt · 用户验证**　For a form binding show index origin explicitly. Test whether a participant selects Oslo after a format switch.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Mixpanel](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-mongodb) · [Netlify →](https://github.com/Billy775326/frontend-md/wiki/Example-netlify)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mongodb.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L405) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-mongodb)
