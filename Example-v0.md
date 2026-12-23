[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# v0 · 生成页面迭代

**Iterate on a generated screen**

白色分栏并列需求和预览，生成失败保留已完成版本，恢复旧稿无需覆盖新稿。

## 1. Before · 模拟反例

Failed generation replaces the preview · 生成失败覆盖旧预览

![v0 · Failed generation replaces the preview](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-before.png)

## 2. Layout · 界面设计

A single prompt and fine-edged white panels give the draft and its output separate frames.

Keep a preview beside the request. Give each generation its own revision and let a user restore one without losing later drafts.

![v0 · Restore v1](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Restore v1` → `v1 restored`

![v0 · v1 restored](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Overwriting the preview on every submission removes the basis for comparison.

**Check in your project · 项目验收**　Submit two revisions, fail a third and restore the first. The second remains available.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/v0.md) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
