[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Cursor · 代码补丁审查

**Review a suggested patch**

暖白背景弱化未改行，按差异块采纳或拒绝，避免整文件替换。

## 1. Before · 模拟反例

All edits share one decision · 两处修改只能一起采纳

![Cursor · All edits share one decision](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-before.png)

## 2. Layout · 界面设计

Warm cream and soft near-black type leave contrast available for code changes.

Keep unchanged lines quiet. Let the reviewer accept a hunk in place and inspect the remaining diff.

![Cursor · Accept first change](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Accept first change` → `1 remaining`

![Cursor · 1 remaining](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A single full-file replacement hides unrelated edits.

**Check in your project · 项目验收**　Reject one of two hunks and verify that only the accepted lines change.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/cursor.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
