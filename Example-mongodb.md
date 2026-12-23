[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# MongoDB · 嵌套文档浏览

**Explore nested documents**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mongodb/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L405) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L107)

## DESIGN.md

**Visual reference · 视觉参考**　Deep teal and green accents give way to white documentation surfaces for dense text.

The main task comes first. **Collection** follows below. 主任务在上，相关资料在页面下方。

[![MongoDB · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design.png)

## DESIGN.md + UX.md

Keep the working surface visible while inspecting a setting. Zoom in or collapse the inspector for more space. 在工作区旁核对设置，可放大画布或收起检查器，保留编辑状态。

[![MongoDB · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mongodb-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mongodb`

`Expand item 1` → `items[1].city`

Open **Collection** and press Esc to return. In the UX version, inspect **Key** alongside your work. Try **Focus** to hide the panel.

打开 **Collection**，按 Esc 返回。切到第二版，可在工作区旁核对 **Key**，再点 **Focus** 收起资料区。

## Review · 设计评审

Show a collapsible field tree with type labels and a copyable path at the current node.

浅色树形区显示字段类型，复制嵌套路径保留数组下标。

**Trade-off · 取舍**　Flattening arrays into columns loses nesting and index context.

**Check in your project · 项目验收**　Open the second array element and copy a child path. Its index survives.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mongodb.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Mixpanel](https://github.com/Billy775326/frontend-md/wiki/Example-mixpanel) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Netlify →](https://github.com/Billy775326/frontend-md/wiki/Example-netlify)
