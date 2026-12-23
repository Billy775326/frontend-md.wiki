[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Netlify · 站点预览验收

**Review a site preview**

白色预览区固定构建版本，出现新构建也不替换正在验收的页面。

## 1. Before · 模拟反例

Preview tracks the newest build · 预览被新构建替换

![Netlify · Preview tracks the newest build](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-before.png)

## 2. Layout · 界面设计

Large rounded white stages frame content, with cyan reserved for the strongest action.

Show a preview and its build status together. Open the selected preview in a separate tab with its version visible.

![Netlify · Finish newer build](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Finish newer build` → `Build 42 ready`

![Netlify · Build 42 ready](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A global latest link can replace the build under review.

**Check in your project · 项目验收**　Finish a newer build while reviewing an older one. The active preview remains pinned.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/netlify.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
