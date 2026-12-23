[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Bitbucket · 合并前审核

**Approve a code change**

蓝色主操作绑定具体修订，差异区始终显示目标分支，新提交使旧确认失效。

## 1. Before · 模拟反例

Approval scope is ambiguous · 逐文件审批却没有修订范围

![Bitbucket · Approval scope is ambiguous](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-before.png)

## 2. Layout · 界面设计

Saturated blue on white singles out a decision. Framed screenshots suggest a bounded comparison area.

Keep the target branch and revision above the diff. Place approval after review with unresolved comments in reach.

![Bitbucket · Load new revision](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Load new revision` → `Approval required`

![Bitbucket · Approval required](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　An approval button on every file suggests a misleading scope.

**Check in your project · 项目验收**　Replace the revision while reviewing. The old approval cannot silently apply to new code.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/bitbucket.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
