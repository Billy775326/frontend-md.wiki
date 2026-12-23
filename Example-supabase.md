[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Supabase · 数据库单行编辑

**Edit a database row**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/supabase/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L477) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L216)

## DESIGN.md

**Visual reference · 视觉参考**　White and near-black surfaces share a single emerald action color.

The main task comes first. **Table schema** follows below. 主任务在上，相关资料在页面下方。

[![Supabase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Table schema nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Table schema。无匹配时可清除条件，恢复原列表。

[![Supabase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#supabase`

`Reverse sort` → `Descending`

Open **Table schema** and press Esc to return. In the UX version, inspect **Primary key** alongside your work. Try **Focus** to hide the panel.

打开 **Table schema**，按 Esc 返回。切到第二版，可在工作区旁核对 **Primary key**，再点 **Focus** 收起资料区。

## Review · 设计评审

Open a row editor with a pinned primary key and a diff of changed fields. Use one save action for that record.

绿色保存只作用于当前主键，表格重新排序不改变编辑对象。

**Trade-off · 取舍**　A global grid save can commit unrelated drafts.

**Check in your project · 项目验收**　Sort the table during editing and verify the change affects the original key only.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/supabase.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Snowflake](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)
