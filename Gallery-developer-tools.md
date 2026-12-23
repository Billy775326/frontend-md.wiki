[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Developer Tools & IDEs · 开发工具与 IDE

<a name="examples"></a>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Bitbucket](https://github.com/Billy775326/frontend-md/wiki/Example-bitbucket) | Approve a code change · 合并前审核 |
| [Cursor](https://github.com/Billy775326/frontend-md/wiki/Example-cursor) | Review a suggested patch · 代码补丁审查 |
| [Expo](https://github.com/Billy775326/frontend-md/wiki/Example-expo) | Distribute a test build · 测试构建分发 |
| [GitHub](https://github.com/Billy775326/frontend-md/wiki/Example-github) | Follow an issue thread · 问题讨论追踪 |
| [GitLab](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab) | Locate a failed pipeline stage · 流水线失败定位 |
| [Jenkins](https://github.com/Billy775326/frontend-md/wiki/Example-jenkins) | Diagnose a build log · 构建日志诊断 |
| [Lovable](https://github.com/Billy775326/frontend-md/wiki/Example-lovable) | Turn a brief into a prototype · 需求转原型 |
| [Nuxt](https://github.com/Billy775326/frontend-md/wiki/Example-nuxt) | Choose a framework module · 框架模块选择 |
| [Raycast](https://github.com/Billy775326/frontend-md/wiki/Example-raycast) | Launch a keyboard command · 键盘命令启动 |
| [Replit](https://github.com/Billy775326/frontend-md/wiki/Example-replit) | Start a runnable workspace · 在线工作区创建 |
| [Retool](https://github.com/Billy775326/frontend-md/wiki/Example-retool) | Bind data to a dashboard · 仪表盘数据绑定 |
| [Storybook](https://github.com/Billy775326/frontend-md/wiki/Example-storybook) | Inspect component states · 组件状态审阅 |
| [Superhuman](https://github.com/Billy775326/frontend-md/wiki/Example-superhuman) | Process an inbox · 收件箱快速处理 |
| [Svelte](https://github.com/Billy775326/frontend-md/wiki/Example-svelte) | Learn through a live example · 交互式编程教程 |
| [Tailwind CSS](https://github.com/Billy775326/frontend-md/wiki/Example-tailwindcss) | Inspect a responsive utility · 响应式样式调试 |
| [Vercel](https://github.com/Billy775326/frontend-md/wiki/Example-vercel) | Compare preview deployments · 预览环境比对 |
| [Vite](https://github.com/Billy775326/frontend-md/wiki/Example-vite) | Identify a slow build step · 构建耗时分析 |
| [Warp](https://github.com/Billy775326/frontend-md/wiki/Example-warp) | Reuse a terminal command · 历史命令复用 |

The first frame illustrates a fictional problem. Open any image to enlarge it. 首图是模拟反例，点击图片可放大。

## Bitbucket · 合并前审核

**Approve a code change**

Approval scope is ambiguous · 逐文件审批却没有修订范围

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Bitbucket · Approval scope is ambiguous](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-before.png) | ![Bitbucket · Load new revision](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-ui.png) | ![Bitbucket · Approval required](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-ux.png) |

**Try · 试一试**　`Load new revision` → `Approval required`

Keep the target branch and revision above the diff. Place approval after review with unresolved comments in reach.

蓝色主操作绑定具体修订，差异区始终显示目标分支，新提交使旧确认失效。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-bitbucket) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Cursor · 代码补丁审查

**Review a suggested patch**

All edits share one decision · 两处修改只能一起采纳

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Cursor · All edits share one decision](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-before.png) | ![Cursor · Accept first change](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-ui.png) | ![Cursor · 1 remaining](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-ux.png) |

**Try · 试一试**　`Accept first change` → `1 remaining`

Keep unchanged lines quiet. Let the reviewer accept a hunk in place and inspect the remaining diff.

暖白背景弱化未改行，按差异块采纳或拒绝，避免整文件替换。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-cursor) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Expo · 测试构建分发

**Distribute a test build**

No build or platform identity · 安装入口缺少平台和版本

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Expo · No build or platform identity](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-before.png) | ![Expo · Android](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-ui.png) | ![Expo · Build A-28](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-ux.png) |

**Try · 试一试**　`Android` → `Build A-28`

Group builds by platform, with version and channel beside each install target. Offer a text link alongside any scan code.

白底按平台分组，扫码和链接共用当前版本与渠道，切换后同步更新。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-expo) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [↑ Index · 目录](#user-content-examples)

## GitHub · 问题讨论追踪

**Follow an issue thread**

Separate threads hide the target · 分散讨论无法直达回复

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![GitHub · Separate threads hide the target](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-before.png) | ![GitHub · Reveal 2 replies](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-ui.png) | ![GitHub · Comment 18](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-ux.png) |

**Try · 试一试**　`Reveal 2 replies` → `Comment 18`

Align comments along one timeline. Link directly to a comment and collapse resolved tangents in place.

细线组织讨论时间轴，直达已折叠回复时展开上下文，避免多层滚动。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-github) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## GitLab · 流水线失败定位

**Locate a failed pipeline stage**

Retry scope is hidden · 重试看不出受影响阶段

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![GitLab · Retry scope is hidden](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-before.png) | ![GitLab · Preview retry](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-ui.png) | ![GitLab · 3 jobs in scope](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-ux.png) |

**Try · 试一试**　`Preview retry` → `3 jobs in scope`

Connect stages in order. Open the first failed job beside its dependencies and identify the retry scope.

方形阶段块串联依赖，失败项旁预览重试范围，避免误跑整个流水线。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Jenkins · 构建日志诊断

**Diagnose a build log**

Latest output hides the first error · 日志末尾无法定位首个错误

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Jenkins · Latest output hides the first error](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-before.png) | ![Jenkins · Jump to error](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-ui.png) | ![Jenkins · Line 082](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-ux.png) |

**Try · 试一试**　`Jump to error` → `Line 082`

Use stage anchors in the contents list. Jump to the first error with neighboring lines and a stable line link.

目录按阶段跳转错误行，日志继续追加时保留原阅读位置。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-jenkins) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Lovable · 需求转原型

**Turn a brief into a prototype**

Setup precedes the brief · 先配环境再写需求

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Lovable · Setup precedes the brief](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-before.png) | ![Lovable · Try a sample](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-ui.png) | ![Lovable · Sample outline](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-ux.png) |

**Try · 试一试**　`Try a sample` → `Sample outline`

Start with a short brief and optional examples. Let a person inspect a proposed outline before generating screens.

暖色画布先收集简短想法，生成前确认提纲，试用样例后可找回自己的输入。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-lovable) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Nuxt · 框架模块选择

**Choose a framework module**

Compatibility is invisible · 列表看不到版本兼容性

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Nuxt · Compatibility is invisible](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-before.png) | ![Nuxt · Nuxt 4](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-ui.png) | ![Nuxt · Needs version 3](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-ux.png) |

**Try · 试一试**　`Nuxt 4` → `Needs version 3`

Expose version compatibility and maintenance status on each result. Put setup commands in the selected module panel.

暗色模块目录先显示兼容性，改变框架版本后解释不可用项并更新安装命令。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nuxt) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Raycast · 键盘命令启动

**Launch a keyboard command**

Commands sit behind nested menus · 高频命令藏在多级菜单

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Raycast · Commands sit behind nested menus](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-before.png) | ![Raycast · Open calendar](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-ui.png) | ![Raycast · Calendar opened](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-ux.png) |

**Try · 试一试**　`Open calendar` → `Calendar opened`

Focus search immediately. Show the highlighted action and shortcut together, with a second decision for destructive commands.

深色命令面板聚焦搜索，键盘选择与执行对象一致，危险命令单独确认。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-raycast) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Replit · 在线工作区创建

**Start a runnable workspace**

Workspace and run share one status · 工作区就绪掩盖运行失败

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Replit · Workspace and run share one status](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-before.png) | ![Replit · Retry first run](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-ui.png) | ![Replit · Running on port 3000](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-ux.png) |

**Try · 试一试**　`Retry first run` → `Running on port 3000`

Let a template seed an editable project brief. Show setup progress separately from the first successful run.

橙色入口从模板创建工作区，区分环境就绪和首次运行，失败复用原环境。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-replit) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Retool · 仪表盘数据绑定

**Bind data to a dashboard**

Field binding lacks a preview · 配置字段时看不到结果

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Retool · Field binding lacks a preview](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-before.png) | ![Retool · Billing city](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-ui.png) | ![Retool · Lyon](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-ux.png) |

**Try · 试一试**　`Billing city` → `Lyon`

Pair a field list with a live table preview. Highlight the column affected by a binding and display sample values.

深浅面板并排展示字段与表格预览，映射时标出受影响列。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-retool) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Storybook · 组件状态审阅

**Inspect component states**

Thumbnails lose state and width · 缩略图缺少具体变体和宽度

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Storybook · Thumbnails lose state and width](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-before.png) | ![Storybook · Error variant](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-ui.png) | ![Storybook · Retry upload](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-ux.png) |

**Try · 试一试**　`Error variant` → `Retry upload`

Keep the story tree beside an isolated canvas. Encode the selected variant and viewport in its shareable link.

浅色目录与独立画布并排，分享链接保留组件变体和视口。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-storybook) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Superhuman · 收件箱快速处理

**Process an inbox**

Toolbars compete with subject lines · 操作条挤占邮件主题空间

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Superhuman · Toolbars compete with subject lines](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-before.png) | ![Superhuman · Archive](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-ui.png) | ![Superhuman · No invoices left](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-ux.png) |

**Try · 试一试**　`Archive` → `No invoices left`

Keep the active message readable while offering keyboard archive and an immediate undo near the count.

浅色阅读面保留当前邮件，快捷归档后即使列表为空也能撤销。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-superhuman) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Svelte · 交互式编程教程

**Learn through a live example**

One reset for all exercises · 全局重置影响无关练习

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Svelte · One reset for all exercises](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-before.png) | ![Svelte · Reset counter](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-ui.png) | ![Svelte · Count · 0](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-ux.png) |

**Try · 试一试**　`Reset counter` → `Count · 0`

Place each runnable example after the relevant paragraph. Keep reset local to that exercise.

衬线正文穿插可运行示例，每道练习单独重置，保留其他试验。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-svelte) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Tailwind CSS · 响应式样式调试

**Inspect a responsive utility**

Static classes hide breakpoints · 静态类名看不出生效条件

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Tailwind CSS · Static classes hide breakpoints](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-before.png) | ![Tailwind CSS · Wide · 840 px](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-ui.png) | ![Tailwind CSS · Three columns](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-ux.png) |

**Try · 试一试**　`Wide · 840 px` → `Three columns`

Let users select a class and resize the specimen. Highlight the active breakpoint and corresponding rule together.

网格对照等宽类名，拖动宽度时同步标出断点和生效规则。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-tailwindcss) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts) · [↑ Index · 目录](#user-content-examples)

## Vercel · 预览环境比对

**Compare preview deployments**

Actions lack an environment · 预览与上线目标混淆

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Vercel · Actions lack an environment](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-before.png) | ![Vercel · Inspect previous](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-ui.png) | ![Vercel · Commit 71cb](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-ux.png) |

**Try · 试一试**　`Inspect previous` → `Commit 71cb`

Keep branch, commit and destination beside each preview link. Isolate promotion behind a target review.

黑白层级突出环境与提交，预览和上线分离，切换版本后先核对目标。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-vercel) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Vite · 构建耗时分析

**Identify a slow build step**

Total hides the slow stage · 总时长无法说明慢在哪一步

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Vite · Total hides the slow stage](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-before.png) | ![Vite · Inspect transform](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-ui.png) | ![Vite · plugin: styles](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-ux.png) |

**Try · 试一试**　`Inspect transform` → `plugin: styles`

Align timings on a shared scale. Select a segment for the plugin and elapsed time, with a textual breakdown below.

暗色分格按统一刻度展示耗时，键盘选中分段后核对插件与明细。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-vite) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Warp · 历史命令复用

**Reuse a terminal command**

History runs immediately · 历史命令未检查目录就执行

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Warp · History runs immediately](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-before.png) | ![Warp · Recall command](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-ui.png) | ![Warp · Awaiting review](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-ux.png) |

**Try · 试一试**　`Recall command` → `Awaiting review`

Keep command and output in a block. Copy a prior command into an editable prompt showing the current directory.

暖灰终端按命令分块，历史记录先填入编辑区，检查当前路径后再运行。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-warp) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
