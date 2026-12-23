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

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/supabase/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L283)

**UX.md**　`Review row #7` → `Pending · #7`　·　Undo / 返回　`Edit draft`

Review the draft against the row primary key before saving. Keep the pending value tied to #7 even when Tokyo becomes the first record. 保存前按主键核对修改，倒序后草稿仍指向 7 号记录，返回可继续编辑。

[![Supabase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#supabase`

`Reverse sort` → `Descending`

Reset the UX version before trying the second image. **UX.md**　`Review row #7` → `Pending · #7`　·　Undo / 返回　`Edit draft`

切换到第二版并重置，再按上面的操作复现右图。打开 **Table schema**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Open a row editor with a pinned primary key and a diff of changed fields. Use one save action for that record.

绿色保存只作用于当前主键，表格重新排序不改变编辑对象。

**Trade-off · 取舍**　A global grid save can commit unrelated drafts.

**Check in your project · 项目验收**　Sort the table during editing and verify the change affects the original key only.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/supabase.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Snowflake](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)
