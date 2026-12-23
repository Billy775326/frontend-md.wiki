[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Jenkins · 构建日志诊断

**Diagnose a build log**

目录按阶段跳转错误行，日志继续追加时保留原阅读位置。

## 1. Before · 模拟反例

Latest output hides the first error · 日志末尾无法定位首个错误

![Jenkins · Latest output hides the first error](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-before.png)

## 2. Layout · 界面设计

Document-like white pages pair a dark header with a contents list and code listings.

Use stage anchors in the contents list. Jump to the first error with neighboring lines and a stable line link.

![Jenkins · Jump to error](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Jump to error` → `Line 082`

![Jenkins · Line 082](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A modal per log section makes adjacent context hard to compare.

**Check in your project · 项目验收**　Append output while reading an error. Its line anchor and scroll position stay fixed.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/jenkins.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
