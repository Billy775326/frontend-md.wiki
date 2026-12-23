[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# MongoDB · 嵌套文档浏览

**Explore nested documents**

浅色树形区显示字段类型，复制嵌套路径保留数组下标。

## 1. Before · 模拟反例

Nested values are flattened · 展开后数组下标丢失

![MongoDB · Nested values are flattened](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-before.png)

## 2. Layout · 界面设计

Deep teal and green accents give way to white documentation surfaces for dense text.

Show a collapsible field tree with type labels and a copyable path at the current node.

![MongoDB · Expand item 1](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Expand item 1` → `items[1].city`

![MongoDB · items(1).city](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Flattening arrays into columns loses nesting and index context.

**Check in your project · 项目验收**　Open the second array element and copy a child path. Its index survives.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mongodb.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
