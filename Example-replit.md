[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Replit · 在线工作区创建

**Start a runnable workspace**

橙色入口从模板创建工作区，区分环境就绪和首次运行，失败复用原环境。

## 1. Before · 模拟反例

Workspace and run share one status · 工作区就绪掩盖运行失败

![Replit · Workspace and run share one status](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-before.png)

## 2. Layout · 界面设计

An illuminated prompt and orange actions stand out on cream, with peach tiles for starting points.

Let a template seed an editable project brief. Show setup progress separately from the first successful run.

![Replit · Retry first run](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Retry first run` → `Running on port 3000`

![Replit · Running on port 3000](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Using the same completion badge for provisioning and execution hides runtime failures.

**Check in your project · 项目验收**　Fail the initial run after setup and verify that retry reuses the workspace.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/replit.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
