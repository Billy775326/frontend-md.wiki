[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Developer Tools & IDEs · 开发工具与 IDE

<a name="examples"></a>

<details>
<summary>Browse 18 examples · 按任务选择示例（18）</summary>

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

</details>

Make the active revision, environment or command unambiguous before changing anything. Keep a path back to the inspected code.

执行前明确版本、环境和命令范围，执行后能回到原代码位置。

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## Bitbucket · 合并前审核

**Approve a code change**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/bitbucket/UX.md)

**User journey · 用户旅程**　A reviewer needs to know whether an approval still covers a changed timeout.

**体验目标**　蓝色主操作绑定具体修订，差异区始终显示目标分支，新提交使旧确认失效。

Both images show the result of **Load new revision**. 两版在同一步截图，其他操作见下方试走路径。

Compare the active timeout against the approved revision, with the target branch above the diff. Invalidate approval if the inspected value changes.

**Base example · 基础示例**　`Load new revision` → `Approval required`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bitbucket-design.png)

**Same action · 同一步操作**　`Load new revision` → `Approval required`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bitbucket-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Bitbucket · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design.png) | [![Bitbucket · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Load new revision</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Change details**，按 Esc 返回，核对操作结果是否保留。

载入新修订，对照已批的 45，再回到修订七确认批准边界。

`Load new revision` → `Compare approved value` → `Compare revision 7`

**UX.md**　`Compare approved value` → `Approved baseline · 45`　·　Undo / 返回　`Close comparison`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-bitbucket) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L1) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Cursor · 代码补丁审查

**Review a suggested patch**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/cursor/UX.md)

**User journey · 用户旅程**　A developer accepts a numeric cleanup but must keep relative units in a stylesheet.

**体验目标**　暖白背景弱化未改行，按差异块采纳或拒绝，避免整文件替换。

Both images show the result of **Accept first change**. 两版在同一步截图，其他操作见下方试走路径。

Make the unit edit independently rejectable. Recompute pending edits per hunk so accepting a size change cannot silently change the unit.

**Base example · 基础示例**　`Accept first change` → `1 remaining`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cursor-design.png)

**Same action · 同一步操作**　`Accept first change` → `1 remaining`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cursor-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Cursor · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png) | [![Cursor · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Accept first change</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **File outline**，按 Esc 返回，核对操作结果是否保留。

拒绝单位修改，采纳数字修改，撤销数字后核对单位仍为 em。

`Reject unit change` → `Accept first change` → `Undo first change`

**UX.md**　`Reject unit change` → `Unit retained`　·　Undo / 返回　`Reopen unit suggestion`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L16)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-cursor) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L11) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Expo · 测试构建分发

**Distribute a test build**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/expo/UX.md)

**User journey · 用户旅程**　A tester preparing a device handoff needs the link to match the selected platform and internal channel.

**体验目标**　白底按平台分组，扫码和链接共用当前版本与渠道，切换后同步更新。

Both images show the result of **Android**. 两版在同一步截图，其他操作见下方试走路径。

Derive a tester handoff from the active build. Always include platform and channel with the link to prevent cross-device mixups.

**Base example · 基础示例**　`Android` → `Build A-28`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/expo-design.png)

**Same action · 同一步操作**　`Android` → `Build A-28`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/expo-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Expo · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png) | [![Expo · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Android</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release notes**，按 Esc 返回，核对操作结果是否保留。

先准备 iOS 测试信息，切到 Android，核对构建号和链接，再切回。

`Prepare tester note` → `Android` → `iOS`

**UX.md**　`Prepare tester note` → `Internal · iOS`　·　Undo / 返回　`Discard note`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L35)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-expo) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L22) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [↑ Index · 目录](#user-content-examples)

## GitHub · 问题讨论追踪

**Follow an issue thread**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/github/UX.md)

**User journey · 用户旅程**　A maintainer arriving through a link needs to understand what Jo verified in a resolved thread.

**体验目标**　细线组织讨论时间轴，直达已折叠回复时展开上下文，避免多层滚动。

Both images show the result of **Reveal 2 replies**. 两版在同一步截图，其他操作见下方试走路径。

Keep the parent question in the timeline when jumping to the last reply. Unfold only this thread and mark the destination.

**Base example · 基础示例**　`Reveal 2 replies` → `Comment 18`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/github-design.png)

**Same action · 同一步操作**　`Reveal 2 replies` → `Comment 18`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/github-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![GitHub · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png) | [![GitHub · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Reveal 2 replies</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Issue details**，按 Esc 返回，核对操作结果是否保留。

展开回复，跳至 Jo，返回讨论并折叠，确认父问题仍在。

`Reveal 2 replies` → `Jump to Jo` → `Return to thread` → `Collapse resolved thread`

**UX.md**　`Jump to Jo` → `Linked reply`　·　Undo / 返回　`Return to thread`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L55)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-github) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L34) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## GitLab · 流水线失败定位

**Locate a failed pipeline stage**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/gitlab/UX.md)

**User journey · 用户旅程**　A release engineer wants to retry one broken test without rerunning a successful build.

**体验目标**　方形阶段块串联依赖，失败项旁预览重试范围，避免误跑整个流水线。

Both images show the result of **Preview retry**. 两版在同一步截图，其他操作见下方试走路径。

Trace the two blocked jobs back to Tests before retry. Explicitly exclude the successful build from the proposed run.

**Base example · 基础示例**　`Preview retry` → `3 jobs in scope`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitlab-design.png)

**Same action · 同一步操作**　`Preview retry` → `3 jobs in scope`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitlab-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![GitLab · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png) | [![GitLab · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Preview retry</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Pipeline details**，按 Esc 返回，核对操作结果是否保留。

跟踪阻塞依赖，预览重跑范围，再取消并核对失败状态。

`Trace blockers` → `Preview retry` → `Cancel retry`

**UX.md**　`Trace blockers` → `Tests → Docs`　·　Undo / 返回　`Hide dependencies`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L75)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L50) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Jenkins · 构建日志诊断

**Diagnose a build log**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/jenkins/UX.md)

**User journey · 用户旅程**　A build owner wants a stable failure line while a log continues to grow.

**体验目标**　目录按阶段跳转错误行，日志继续追加时保留原阅读位置。

Both images show the result of **Jump to error**. 两版在同一步截图，其他操作见下方试走路径。

Bookmark the failed line independently of the latest output. Preserve line numbers when switching between the error and the tail.

**Base example · 基础示例**　`Jump to error` → `Line 082`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jenkins-design.png)

**Same action · 同一步操作**　`Jump to error` → `Line 082`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jenkins-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Jenkins · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png) | [![Jenkins · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Jump to error</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build metadata**，按 Esc 返回，核对操作结果是否保留。

定位第 82 行并固定，返回最新日志，再用阶段入口核对文件名。

`Jump to error` → `Pin failure` → `Back to latest` → `Jump to error`

**UX.md**　`Pin failure` → `082 · missing sample.csv`　·　Undo / 返回　`Remove bookmark`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L86)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-jenkins) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L61) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Lovable · 需求转原型

**Turn a brief into a prototype**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/lovable/UX.md)

**User journey · 用户旅程**　A first-time builder needs an example of a good brief without sacrificing a half-written idea.

**体验目标**　暖色画布先收集简短想法，生成前确认提纲，试用样例后可找回自己的输入。

Both images show the result of **Try a sample**. 两版在同一步截图，其他操作见下方试走路径。

Let the author inspect the plan in a quiet reading view before generating. Keep the sample separate from the editable personal brief.

**Base example · 基础示例**　`Try a sample` → `Sample outline`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lovable-design.png)

**Same action · 同一步操作**　`Try a sample` → `Sample outline`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lovable-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Lovable · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design.png) | [![Lovable · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Try a sample</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project notes**，按 Esc 返回，核对操作结果是否保留。

试用园艺样例并查看提纲，回到自己的需求，核对提纲随之恢复。

`Try a sample` → `Review outline` → `Return to editing` → `Back to my brief` → `Review outline`

**UX.md**　`Review outline` → `1 · Reading list`　·　Undo / 返回　`Return to editing`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L96)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-lovable) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L76) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Nuxt · 框架模块选择

**Choose a framework module**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/nuxt/UX.md)

**User journey · 用户旅程**　A maintainer upgrading a site must omit incompatible modules from the install command.

**体验目标**　暗色模块目录先显示兼容性，改变框架版本后解释不可用项并更新安装命令。

Both images show the result of **Nuxt 4**. 两版在同一步截图，其他操作见下方试走路径。

Build a single install list from compatible modules. Switching to version 4 must remove the legacy chart from the command and explain why.

**Base example · 基础示例**　`Nuxt 4` → `Needs version 3`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nuxt-design.png)

**Same action · 同一步操作**　`Nuxt 4` → `Needs version 3`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nuxt-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Nuxt · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png) | [![Nuxt · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Nuxt 4</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project setup**，按 Esc 返回，核对操作结果是否保留。

整理可安装模块，换到第四版，核对旧图表为何缺席，再退回。

`Prepare compatible install` → `Nuxt 4` → `Nuxt 3`

**UX.md**　`Prepare compatible install` → `image-tools legacy-charts`　·　Undo / 返回　`Close install list`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L116)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nuxt) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L89) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Raycast · 键盘命令启动

**Launch a keyboard command**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/raycast/UX.md)

**User journey · 用户旅程**　A keyboard user searching for cal wants to disambiguate a utility from a calendar before launch.

**体验目标**　深色命令面板聚焦搜索，键盘选择与执行对象一致，危险命令单独确认。

Both images show the result of **Open calendar**. 两版在同一步截图，其他操作见下方试走路径。

Resolve the ambiguous query before running a command. Let the calculator preview replace the calendar result without opening either application.

**Base example · 基础示例**　`Open calendar` → `Calendar opened`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/raycast-design.png)

**Same action · 同一步操作**　`Open calendar` → `Calendar opened`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/raycast-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Raycast · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png) | [![Raycast · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Open calendar</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Command details**，按 Esc 返回，核对操作结果是否保留。

预览计算器，返回候选，打开日历，再回到原搜索。

`Preview calculator` → `Back to matches` → `Open calendar` → `Return to commands`

**UX.md**　`Preview calculator` → `Calculator · Local`　·　Undo / 返回　`Back to matches`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L127)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-raycast) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L102) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Replit · 在线工作区创建

**Start a runnable workspace**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/replit/UX.md)

**User journey · 用户旅程**　A student needs to retry a busy port without creating a second development workspace.

**体验目标**　橙色入口从模板创建工作区，区分环境就绪和首次运行，失败复用原环境。

Both images show the result of **Retry first run**. 两版在同一步截图，其他操作见下方试走路径。

Keep the workspace identity next to a first-run log. On retry append the recovered port so a failed launch cannot look like a lost workspace.

**Base example · 基础示例**　`Retry first run` → `Running on port 3000`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replit-design.png)

**Same action · 同一步操作**　`Retry first run` → `Running on port 3000`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replit-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Replit · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png) | [![Replit · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Retry first run</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Environment**，按 Esc 返回，核对操作结果是否保留。

重试首次启动，检查两次端口记录，重现失败后核对环境编号。

`Retry first run` → `Show launch history` → `Replay failure`

**UX.md**　`Show launch history` → `Attempt 1`　·　Undo / 返回　`Hide history`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L147)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-replit) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L113) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Retool · 仪表盘数据绑定

**Bind data to a dashboard**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/retool/UX.md)

**User journey · 用户旅程**　An operations builder wants to preview the scope of replacing a home address mapping with a billing field.

**体验目标**　深浅面板并排展示字段与表格预览，映射时标出受影响列。

Both images show the result of **Billing city**. 两版在同一步截图，其他操作见下方试走路径。

Inspect the proposed city mapping by record. Line up both address values and keep the name column stable for verification.

**Base example · 基础示例**　`Billing city` → `Lyon`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/retool-design.png)

**Same action · 同一步操作**　`Billing city` → `Lyon`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/retool-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Retool · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png) | [![Retool · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Billing city</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Schema**，按 Esc 返回，核对操作结果是否保留。

切到开票城市，比较两行映射，再切回家庭城市核对原值。

`Billing city` → `Compare city fields` → `Home city`

**UX.md**　`Compare city fields` → `Paris → Lyon`　·　Undo / 返回　`Show mapped table`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L163)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-retool) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L123) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Storybook · 组件状态审阅

**Inspect component states**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/storybook/UX.md)

**User journey · 用户旅程**　A designer reporting an upload bug must share the failing state at the correct preview width.

**体验目标**　浅色目录与独立画布并排，分享链接保留组件变体和视口。

Both images show the result of **Error variant**. 两版在同一步截图，其他操作见下方试走路径。

Change the canvas width independently of upload state. Encode both in the share query, including when reproducing the error.

**Base example · 基础示例**　`Error variant` → `Retry upload`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/storybook-design.png)

**Same action · 同一步操作**　`Error variant` → `Retry upload`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/storybook-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Storybook · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png) | [![Storybook · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Error variant</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Component notes**，按 Esc 返回，核对操作结果是否保留。

扩大画布，选错误变体，缩回窄屏，核对链接中仍然是错误状态。

`Use 640 px canvas` → `Error variant` → `Use 360 px canvas`

**UX.md**　`Use 640 px canvas` → `w=640`　·　Undo / 返回　`Use 360 px canvas`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L186)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-storybook) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L140) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Superhuman · 收件箱快速处理

**Process an inbox**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/superhuman/UX.md)

**User journey · 用户旅程**　A bookkeeper archives the last invoice and needs to know where it went before undoing.

**体验目标**　浅色阅读面保留当前邮件，快捷归档后即使列表为空也能撤销。

Both images show the result of **Archive**. 两版在同一步截图，其他操作见下方试走路径。

Expose the archived message in All mail even when the current invoice list is empty. Undo must restore its unread place.

**Base example · 基础示例**　`Archive` → `No invoices left`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/superhuman-design.png)

**Same action · 同一步操作**　`Archive` → `No invoices left`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/superhuman-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Superhuman · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png) | [![Superhuman · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Archive</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

归档最后一封账单，在全部邮件确认位置，撤销并检查发件人。

`Archive` → `Check All mail` → `Undo archive`

**UX.md**　`Check All mail` → `All mail · North Studio`　·　Undo / 返回　`Back to invoices`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L204)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-superhuman) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L155) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Svelte · 交互式编程教程

**Learn through a live example**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/svelte/UX.md)

**User journey · 用户旅程**　A learner wants to reset the counter example without resetting a separate greeting experiment.

**体验目标**　衬线正文穿插可运行示例，每道练习单独重置，保留其他试验。

Both images show the result of **Reset counter**. 两版在同一步截图，其他操作见下方试走路径。

Allow the greeting exercise to load its own starting value without touching the counter. Reverse that action to recover the learner’s text.

**Base example · 基础示例**　`Reset counter` → `Count · 0`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/svelte-design.png)

**Same action · 同一步操作**　`Reset counter` → `Count · 0`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/svelte-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Svelte · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png) | [![Svelte · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Reset counter</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Lesson plan**，按 Esc 返回，核对操作结果是否保留。

恢复计数器初值，预览问候语默认值，再找回自己的问候语和计数。

`Reset counter` → `Preview default greeting` → `Recover my greeting` → `Restore local edits`

**UX.md**　`Preview default greeting` → `Starter · Good morning`　·　Undo / 返回　`Recover my greeting`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L219)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-svelte) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L169) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Tailwind CSS · 响应式样式调试

**Inspect a responsive utility**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/tailwindcss/UX.md)

**User journey · 用户旅程**　A layout author wants to predict exactly when one column becomes three.

**体验目标**　网格对照等宽类名，拖动宽度时同步标出断点和生效规则。

Both images show the result of **Wide · 840 px**. 两版在同一步截图，其他操作见下方试走路径。

Show a breakpoint ruler with the active utility. Moving the specimen across md must change both the rule and column count.

**Base example · 基础示例**　`Wide · 840 px` → `Three columns`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tailwindcss-design.png)

**Same action · 同一步操作**　`Wide · 840 px` → `Three columns`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tailwindcss-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Tailwind CSS · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png) | [![Tailwind CSS · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Wide · 840 px</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Style rules**，按 Esc 返回，核对操作结果是否保留。

查看小屏离断点还有多远，转到宽屏，核对类名和断点差再缩回。

`Measure breakpoint` → `Wide · 840 px` → `Small · 360 px`

**UX.md**　`Measure breakpoint` → `408 px below md`　·　Undo / 返回　`Hide measurements`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L230)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-tailwindcss) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L183) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts) · [↑ Index · 目录](#user-content-examples)

## Vercel · 预览环境比对

**Compare preview deployments**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/vercel/UX.md)

**User journey · 用户旅程**　A deployer needs to inspect a prior preview without changing the live commit.

**体验目标**　黑白层级突出环境与提交，预览和上线分离，切换版本后先核对目标。

Both images show the result of **Inspect previous**. 两版在同一步截图，其他操作见下方试走路径。

Compare preview and production identifiers before requesting promotion. Keep the live target explicit even while inspecting a previous build.

**Base example · 基础示例**　`Inspect previous` → `Commit 71cb`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vercel-design.png)

**Same action · 同一步操作**　`Inspect previous` → `Commit 71cb`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vercel-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Vercel · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design.png) | [![Vercel · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Inspect previous</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project details**，按 Esc 返回，核对操作结果是否保留。

打开之前的构建并核对环境差异，退出预览后确认线上提交未变。

`Inspect previous` → `Compare environments` → `Close environment diff` → `Close preview`

**UX.md**　`Compare environments` → `Live · a15d`　·　Undo / 返回　`Close environment diff`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L245)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-vercel) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L192) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Vite · 构建耗时分析

**Identify a slow build step**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/vite/UX.md)

**User journey · 用户旅程**　A performance engineer must identify the dominant plugin by share and verify its absolute cost.

**体验目标**　暗色分格按统一刻度展示耗时，键盘选中分段后核对插件与明细。

Both images show the result of **Inspect transform**. 两版在同一步截图，其他操作见下方试走路径。

Normalize each build stage against total build time. Let developers inspect the longest stage without losing the relative cost.

**Base example · 基础示例**　`Inspect transform` → `plugin: styles`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vite-design.png)

**Same action · 同一步操作**　`Inspect transform` → `plugin: styles`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vite-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Vite · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design.png) | [![Vite · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Inspect transform</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build inputs**，按 Esc 返回，核对操作结果是否保留。

切换耗时占比，查看转换插件，再换回毫秒核对真实耗时。

`Show time shares` → `Inspect transform` → `Use durations`

**UX.md**　`Show time shares` → `76.4%`　·　Undo / 返回　`Use durations`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L260)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-vite) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L209) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Warp · 历史命令复用

**Reuse a terminal command**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/warp/UX.md)

**User journey · 用户旅程**　A terminal user needs to verify the current working directory before reusing a test command.

**体验目标**　暖灰终端按命令分块，历史记录先填入编辑区，检查当前路径后再运行。

Both images show the result of **Recall command**. 两版在同一步截图，其他操作见下方试走路径。

Show a working-directory diff beside the recalled command. Keep the current path visible while the user edits, with execution separate.

**Base example · 基础示例**　`Recall command` → `Awaiting review`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/warp-design.png)

**Same action · 同一步操作**　`Recall command` → `Awaiting review`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/warp-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Warp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png) | [![Warp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Recall command</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Session details**，按 Esc 返回，核对操作结果是否保留。

找回命令，比对目录，清空提示行，确认没有新执行记录。

`Recall command` → `Compare folders` → `Hide folder diff` → `Clear prompt`

**UX.md**　`Compare folders` → `Directory changed`　·　Undo / 返回　`Hide folder diff`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L283)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-warp) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L217) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
