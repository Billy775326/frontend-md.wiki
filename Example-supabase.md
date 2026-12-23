[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Supabase · 数据库单行编辑

**Edit a database row**

绿色保存只作用于当前主键，表格重新排序不改变编辑对象。

## 1. Before · 模拟反例

One save for the entire grid · 整表保存可能误改其他行

![Supabase · One save for the entire grid](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-before.png)

## 2. Layout · 界面设计

White and near-black surfaces share a single emerald action color.

Open a row editor with a pinned primary key and a diff of changed fields. Use one save action for that record.

![Supabase · Reverse sort](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Reverse sort` → `Descending`

![Supabase · Descending](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/supabase-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A global grid save can commit unrelated drafts.

**Check in your project · 项目验收**　Sort the table during editing and verify the change affects the original key only.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/supabase.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
