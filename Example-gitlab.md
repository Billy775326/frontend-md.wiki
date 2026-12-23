[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# GitLab · 流水线失败定位

**Locate a failed pipeline stage**

方形阶段块串联依赖，失败项旁预览重试范围，避免误跑整个流水线。

## 1. Before · 模拟反例

Retry scope is hidden · 重试看不出受影响阶段

![GitLab · Retry scope is hidden](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-before.png)

## 2. Layout · 界面设计

Square graphite sections and mono labels give stage names and identifiers distinct weight.

Connect stages in order. Open the first failed job beside its dependencies and identify the retry scope.

![GitLab · Preview retry](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Preview retry` → `3 jobs in scope`

![GitLab · 3 jobs in scope](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A single pipeline retry obscures which successful stages would repeat.

**Check in your project · 项目验收**　Select a failed job with two dependents. Preview exactly which jobs a retry includes.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/gitlab.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
