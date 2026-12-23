[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Supabase · 数据库单行编辑

**Edit a database row**

**给参与者的任务**　想把 Oslo 改成另一个城市。调整记录顺序后指出会写到哪个主键，哪些值依旧没保存。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　An administrator editing a city must keep the draft on its original row after the grid reverses.

**体验目标**　绿色保存只作用于当前主键，表格重新排序不改变编辑对象。

Both images show the result of **Reverse sort**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Row editor**
>
> Review a city change while reordering the member table.

**Base example · 基础示例**　`Reverse sort` → `Descending`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Ascending order
Descending by ID
Key | City | Role
8 | Tokyo | Reader
7 | Oslo | Author
Editing #7
Stored city · Oslo
City · draft · Bergen
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/supabase-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/supabase/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L216)

[![Supabase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design.png)

**Visual reference · 视觉参考**　White and near-black surfaces share a single emerald action color.

## DESIGN.md + UX.md

Review the draft against the row primary key before saving. Keep the pending value tied to #7 even when Tokyo becomes the first record. 保存前按主键核对修改，倒序后草稿仍指向 7 号记录，返回可继续编辑。

**Same action · 同一步操作**　`Reverse sort` → `Descending`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Ascending order
Descending by ID
Key | City | Role
8 | Tokyo | Reader
7 | Oslo | Author
City draft · #7
Oslo
Bergen
Editing #7
Stored city · Oslo
City · draft · Bergen
Review row #7
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/supabase-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/supabase/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L283)

[![Supabase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#supabase`

Reset before each trial. Keep the steps within a trial together. Open **Table schema** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Table schema**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　检查第七行草稿，倒序排列再恢复，核对待保存的城市与主键。

`Review row #7` → `Reverse sort` → `Ascending order`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L175)

**Separate trial · 重置后另试**

**UX.md**　`Review row #7` → `Pending · #7`　·　Undo / 返回　`Edit draft`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Reverse sort
Ascending by ID
Key | City | Role
7 | Oslo | Author
8 | Tokyo | Reader
Editing #7
Stored city · Oslo
City · draft · Bergen
Edit draft
Pending · #7
Oslo → Bergen
~~~

</details>

## Review · 设计评审

Open a row editor with a pinned primary key and a diff of changed fields. Use one save action for that record.

**Trade-off · 取舍**　A global grid save can commit unrelated drafts.

**Check in your project · 项目验收**　Sort the table during editing and verify the change affects the original key only.

**Study prompt · 用户验证**　For a price book anchor edits to SKU. Ask which value would be overwritten and count incorrect row predictions.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/supabase.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L477) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Snowflake](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)
