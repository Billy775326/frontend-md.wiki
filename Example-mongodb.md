[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# MongoDB · 嵌套文档浏览

**Explore nested documents**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mongodb-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mongodb/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L107)

[![MongoDB · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png)

**Visual reference · 视觉参考**　Deep teal and green accents give way to white documentation surfaces for dense text.

## DESIGN.md + UX.md

Switch the field path between dot syntax and JSON Pointer. Preserve the selected array position when descending into city. 在点路径与 JSON Pointer 间切换，展开数组对象后保留下标与字段名。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mongodb-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/mongodb/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L134)

[![MongoDB · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mongodb`

Choose a version and reset before each action. Open **Collection** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Collection**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show a collapsible field tree with type labels and a copyable path at the current node.

浅色树形区显示字段类型，复制嵌套路径保留数组下标。

**Trade-off · 取舍**　Flattening arrays into columns loses nesting and index context.

**Check in your project · 项目验收**　Open the second array element and copy a child path. Its index survives.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mongodb.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L405) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Mixpanel](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Netlify →](https://github.com/Billy775326/frontend-md/wiki/Example-netlify)
