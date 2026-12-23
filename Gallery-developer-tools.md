[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Developer Tools & IDEs · 开发工具与 IDE

<a name="examples"></a>

[Bitbucket](#user-content-example-bitbucket) · [Cursor](#user-content-example-cursor) · [Expo](#user-content-example-expo) · [GitHub](#user-content-example-github) · [GitLab](#user-content-example-gitlab) · [Jenkins](#user-content-example-jenkins) · [Lovable](#user-content-example-lovable) · [Nuxt](#user-content-example-nuxt) · [Raycast](#user-content-example-raycast) · [Replit](#user-content-example-replit) · [Retool](#user-content-example-retool) · [Storybook](#user-content-example-storybook) · [Superhuman](#user-content-example-superhuman) · [Svelte](#user-content-example-svelte) · [Tailwind CSS](#user-content-example-tailwindcss) · [Vercel](#user-content-example-vercel) · [Vite](#user-content-example-vite) · [Warp](#user-content-example-warp)

<details>
<summary>All 18 walkthroughs · 按任务打开完整案例（18）</summary>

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

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-bitbucket"></a>

## Bitbucket · 合并前审核

**Approve a code change**　·　`Load new revision` → `Approval required`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design.png" width="49%" align="top" alt="Bitbucket · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png" width="49%" align="top" alt="Bitbucket · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design.png" width="100%" align="top" alt="Bitbucket · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png" width="100%" align="top" alt="Bitbucket · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-bitbucket)

</details>

Compare the active timeout against the approved revision, with the target branch above the diff. Invalidate approval if the inspected value changes. 把当前超时值跟已批修订对齐，加载新提交后显示净变化和失效的审批。

<details>
<summary>Try both pages · 试一试　Load new revision</summary>

A reviewer needs to know whether an approval still covers a changed timeout.

蓝色主操作绑定具体修订，差异区始终显示目标分支，新提交使旧确认失效。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Change details**，按 Esc 返回，核对操作结果是否保留。

载入新修订，对照已批的 45，再回到修订七确认批准边界。

`Load new revision` → `Compare approved value` → `Compare revision 7`

**UX.md**　`Compare approved value` → `Approved baseline · 45`　·　Undo / 返回　`Close comparison`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L1)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-bitbucket) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/bitbucket/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-cursor"></a>

## Cursor · 代码补丁审查

**Review a suggested patch**　·　`Accept first change` → `1 remaining`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png" width="49%" align="top" alt="Cursor · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png" width="49%" align="top" alt="Cursor · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png" width="100%" align="top" alt="Cursor · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png" width="100%" align="top" alt="Cursor · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-cursor)

</details>

Make the unit edit independently rejectable. Recompute pending edits per hunk so accepting a size change cannot silently change the unit. 逐块处理建议，拒绝单位修改后仍能采纳尺寸修改，计数跟随两项决定。

<details>
<summary>Try both pages · 试一试　Accept first change</summary>

A developer accepts a numeric cleanup but must keep relative units in a stylesheet.

暖白背景弱化未改行，按差异块采纳或拒绝，避免整文件替换。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **File outline**，按 Esc 返回，核对操作结果是否保留。

拒绝单位修改，采纳数字修改，撤销数字后核对单位仍为 em。

`Reject unit change` → `Accept first change` → `Undo first change`

**UX.md**　`Reject unit change` → `Unit retained`　·　Undo / 返回　`Reopen unit suggestion`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L11)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L16)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-cursor) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/cursor/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-expo"></a>

## Expo · 测试构建分发

**Distribute a test build**　·　`Android` → `Build A-28`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png" width="49%" align="top" alt="Expo · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png" width="49%" align="top" alt="Expo · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png" width="100%" align="top" alt="Expo · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png" width="100%" align="top" alt="Expo · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-expo)

</details>

Derive a tester handoff from the active build. Always include platform and channel with the link to prevent cross-device mixups. 按平台生成测试交接信息，切换系统时同时更新构建号和下载地址。

<details>
<summary>Try both pages · 试一试　Android</summary>

A tester preparing a device handoff needs the link to match the selected platform and internal channel.

白底按平台分组，扫码和链接共用当前版本与渠道，切换后同步更新。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release notes**，按 Esc 返回，核对操作结果是否保留。

先准备 iOS 测试信息，切到 Android，核对构建号和链接，再切回。

`Prepare tester note` → `Android` → `iOS`

**UX.md**　`Prepare tester note` → `Internal · iOS`　·　Undo / 返回　`Discard note`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L22)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L35)

[01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-expo) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/expo/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-github"></a>

## GitHub · 问题讨论追踪

**Follow an issue thread**　·　`Reveal 2 replies` → `Comment 18`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png" width="49%" align="top" alt="GitHub · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png" width="49%" align="top" alt="GitHub · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png" width="100%" align="top" alt="GitHub · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png" width="100%" align="top" alt="GitHub · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-github)

</details>

Keep the parent question in the timeline when jumping to the last reply. Unfold only this thread and mark the destination. 从讨论串直达最后一条回复，自动展开父级并标记落点，返回后恢复原展开状态。

<details>
<summary>Try both pages · 试一试　Reveal 2 replies</summary>

A maintainer arriving through a link needs to understand what Jo verified in a resolved thread.

细线组织讨论时间轴，直达已折叠回复时展开上下文，避免多层滚动。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Issue details**，按 Esc 返回，核对操作结果是否保留。

展开回复，跳至 Jo，返回讨论并折叠，确认父问题仍在。

`Reveal 2 replies` → `Jump to Jo` → `Return to thread` → `Collapse resolved thread`

**UX.md**　`Jump to Jo` → `Linked reply`　·　Undo / 返回　`Return to thread`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L34)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L55)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-github) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/github/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-gitlab"></a>

## GitLab · 流水线失败定位

**Locate a failed pipeline stage**　·　`Preview retry` → `3 jobs in scope`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png" width="49%" align="top" alt="GitLab · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png" width="49%" align="top" alt="GitLab · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png" width="100%" align="top" alt="GitLab · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png" width="100%" align="top" alt="GitLab · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-gitlab)

</details>

Trace the two blocked jobs back to Tests before retry. Explicitly exclude the successful build from the proposed run. 沿流水线查看阻塞依赖，重试预览列出下游任务并明确已成功的构建不重跑。

<details>
<summary>Try both pages · 试一试　Preview retry</summary>

A release engineer wants to retry one broken test without rerunning a successful build.

方形阶段块串联依赖，失败项旁预览重试范围，避免误跑整个流水线。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Pipeline details**，按 Esc 返回，核对操作结果是否保留。

跟踪阻塞依赖，预览重跑范围，再取消并核对失败状态。

`Trace blockers` → `Preview retry` → `Cancel retry`

**UX.md**　`Trace blockers` → `Tests → Docs`　·　Undo / 返回　`Hide dependencies`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L50)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L75)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/gitlab/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-jenkins"></a>

## Jenkins · 构建日志诊断

**Diagnose a build log**　·　`Jump to error` → `Line 082`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png" width="49%" align="top" alt="Jenkins · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png" width="49%" align="top" alt="Jenkins · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png" width="100%" align="top" alt="Jenkins · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png" width="100%" align="top" alt="Jenkins · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-jenkins)

</details>

Bookmark the failed line independently of the latest output. Preserve line numbers when switching between the error and the tail. 把失败行固定为书签，切回实时日志后仍保留原行号和错误上下文。

<details>
<summary>Try both pages · 试一试　Jump to error</summary>

A build owner wants a stable failure line while a log continues to grow.

目录按阶段跳转错误行，日志继续追加时保留原阅读位置。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build metadata**，按 Esc 返回，核对操作结果是否保留。

定位第 82 行并固定，返回最新日志，再用阶段入口核对文件名。

`Jump to error` → `Pin failure` → `Back to latest` → `Jump to error`

**UX.md**　`Pin failure` → `082 · missing sample.csv`　·　Undo / 返回　`Remove bookmark`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L61)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L86)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-jenkins) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/jenkins/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-lovable"></a>

## Lovable · 需求转原型

**Turn a brief into a prototype**　·　`Try a sample` → `Sample outline`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design.png" width="49%" align="top" alt="Lovable · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design-ux.png" width="49%" align="top" alt="Lovable · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design.png" width="100%" align="top" alt="Lovable · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design-ux.png" width="100%" align="top" alt="Lovable · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-lovable)

</details>

Let the author inspect the plan in a quiet reading view before generating. Keep the sample separate from the editable personal brief. 生成前单独检查提纲，示例和自己的方案使用不同清单，关闭后继续编辑原草稿。

<details>
<summary>Try both pages · 试一试　Try a sample</summary>

A first-time builder needs an example of a good brief without sacrificing a half-written idea.

暖色画布先收集简短想法，生成前确认提纲，试用样例后可找回自己的输入。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project notes**，按 Esc 返回，核对操作结果是否保留。

试用园艺样例并查看提纲，回到自己的需求，核对提纲随之恢复。

`Try a sample` → `Review outline` → `Return to editing` → `Back to my brief` → `Review outline`

**UX.md**　`Review outline` → `1 · Reading list`　·　Undo / 返回　`Return to editing`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L76)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L96)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-lovable) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/lovable/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-nuxt"></a>

## Nuxt · 框架模块选择

**Choose a framework module**　·　`Nuxt 4` → `Needs version 3`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png" width="49%" align="top" alt="Nuxt · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png" width="49%" align="top" alt="Nuxt · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png" width="100%" align="top" alt="Nuxt · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png" width="100%" align="top" alt="Nuxt · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nuxt)

</details>

Build a single install list from compatible modules. Switching to version 4 must remove the legacy chart from the command and explain why. 按当前框架版本组合可执行命令，切到 4 时移除旧图表模块并保留原因。

<details>
<summary>Try both pages · 试一试　Nuxt 4</summary>

A maintainer upgrading a site must omit incompatible modules from the install command.

暗色模块目录先显示兼容性，改变框架版本后解释不可用项并更新安装命令。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project setup**，按 Esc 返回，核对操作结果是否保留。

整理可安装模块，换到第四版，核对旧图表为何缺席，再退回。

`Prepare compatible install` → `Nuxt 4` → `Nuxt 3`

**UX.md**　`Prepare compatible install` → `image-tools legacy-charts`　·　Undo / 返回　`Close install list`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L89)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L116)

[03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-nuxt) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/nuxt/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-raycast"></a>

## Raycast · 键盘命令启动

**Launch a keyboard command**　·　`Open calendar` → `Calendar opened`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png" width="49%" align="top" alt="Raycast · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png" width="49%" align="top" alt="Raycast · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png" width="100%" align="top" alt="Raycast · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png" width="100%" align="top" alt="Raycast · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-raycast)

</details>

Resolve the ambiguous query before running a command. Let the calculator preview replace the calendar result without opening either application. 搜索结果可直接切换到计算器预览，回到日历后再执行，避免误开应用。

<details>
<summary>Try both pages · 试一试　Open calendar</summary>

A keyboard user searching for cal wants to disambiguate a utility from a calendar before launch.

深色命令面板聚焦搜索，键盘选择与执行对象一致，危险命令单独确认。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Command details**，按 Esc 返回，核对操作结果是否保留。

预览计算器，返回候选，打开日历，再回到原搜索。

`Preview calculator` → `Back to matches` → `Open calendar` → `Return to commands`

**UX.md**　`Preview calculator` → `Calculator · Local`　·　Undo / 返回　`Back to matches`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L102)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L127)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-raycast) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/raycast/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-replit"></a>

## Replit · 在线工作区创建

**Start a runnable workspace**　·　`Retry first run` → `Running on port 3000`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png" width="49%" align="top" alt="Replit · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png" width="49%" align="top" alt="Replit · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png" width="100%" align="top" alt="Replit · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png" width="100%" align="top" alt="Replit · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-replit)

</details>

Keep the workspace identity next to a first-run log. On retry append the recovered port so a failed launch cannot look like a lost workspace. 按工作区查看首次运行记录，重试后追加新端口，区分环境就绪和应用启动。

<details>
<summary>Try both pages · 试一试　Retry first run</summary>

A student needs to retry a busy port without creating a second development workspace.

橙色入口从模板创建工作区，区分环境就绪和首次运行，失败复用原环境。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Environment**，按 Esc 返回，核对操作结果是否保留。

重试首次启动，检查两次端口记录，重现失败后核对环境编号。

`Retry first run` → `Show launch history` → `Replay failure`

**UX.md**　`Show launch history` → `Attempt 1`　·　Undo / 返回　`Hide history`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L113)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L147)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-replit) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/replit/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-retool"></a>

## Retool · 仪表盘数据绑定

**Bind data to a dashboard**　·　`Billing city` → `Lyon`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png" width="49%" align="top" alt="Retool · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png" width="49%" align="top" alt="Retool · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design.png" width="100%" align="top" alt="Retool · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/retool-design-ux.png" width="100%" align="top" alt="Retool · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-retool)

</details>

Inspect the proposed city mapping by record. Line up both address values and keep the name column stable for verification. 逐行对照居住和账单城市，切换字段后突出映射结果，姓名列不参与修改。

<details>
<summary>Try both pages · 试一试　Billing city</summary>

An operations builder wants to preview the scope of replacing a home address mapping with a billing field.

深浅面板并排展示字段与表格预览，映射时标出受影响列。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Schema**，按 Esc 返回，核对操作结果是否保留。

切到开票城市，比较两行映射，再切回家庭城市核对原值。

`Billing city` → `Compare city fields` → `Home city`

**UX.md**　`Compare city fields` → `Paris → Lyon`　·　Undo / 返回　`Show mapped table`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L123)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L163)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-retool) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/retool/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-storybook"></a>

## Storybook · 组件状态审阅

**Inspect component states**　·　`Error variant` → `Retry upload`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png" width="49%" align="top" alt="Storybook · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png" width="49%" align="top" alt="Storybook · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png" width="100%" align="top" alt="Storybook · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png" width="100%" align="top" alt="Storybook · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-storybook)

</details>

Change the canvas width independently of upload state. Encode both in the share query, including when reproducing the error. 画布宽度独立于上传状态，切换变体后分享链接同时携带状态和宽度。

<details>
<summary>Try both pages · 试一试　Error variant</summary>

A designer reporting an upload bug must share the failing state at the correct preview width.

浅色目录与独立画布并排，分享链接保留组件变体和视口。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Component notes**，按 Esc 返回，核对操作结果是否保留。

扩大画布，选错误变体，缩回窄屏，核对链接中仍然是错误状态。

`Use 640 px canvas` → `Error variant` → `Use 360 px canvas`

**UX.md**　`Use 640 px canvas` → `w=640`　·　Undo / 返回　`Use 360 px canvas`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L140)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L186)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-storybook) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/storybook/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-superhuman"></a>

## Superhuman · 收件箱快速处理

**Process an inbox**　·　`Archive` → `No invoices left`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png" width="49%" align="top" alt="Superhuman · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png" width="49%" align="top" alt="Superhuman · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png" width="100%" align="top" alt="Superhuman · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png" width="100%" align="top" alt="Superhuman · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-superhuman)

</details>

Expose the archived message in All mail even when the current invoice list is empty. Undo must restore its unread place. 归档后可在全部邮件中找回原信，列表清空时也保留撤销入口。

<details>
<summary>Try both pages · 试一试　Archive</summary>

A bookkeeper archives the last invoice and needs to know where it went before undoing.

浅色阅读面保留当前邮件，快捷归档后即使列表为空也能撤销。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

归档最后一封账单，在全部邮件确认位置，撤销并检查发件人。

`Archive` → `Check All mail` → `Undo archive`

**UX.md**　`Check All mail` → `All mail · North Studio`　·　Undo / 返回　`Back to invoices`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L155)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L204)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-superhuman) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/superhuman/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-svelte"></a>

## Svelte · 交互式编程教程

**Learn through a live example**　·　`Reset counter` → `Count · 0`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png" width="49%" align="top" alt="Svelte · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png" width="49%" align="top" alt="Svelte · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png" width="100%" align="top" alt="Svelte · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png" width="100%" align="top" alt="Svelte · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-svelte)

</details>

Allow the greeting exercise to load its own starting value without touching the counter. Reverse that action to recover the learner’s text. 问候语单独预览初始值，再切回自己的内容，重置计数器不影响该练习。

<details>
<summary>Try both pages · 试一试　Reset counter</summary>

A learner wants to reset the counter example without resetting a separate greeting experiment.

衬线正文穿插可运行示例，每道练习单独重置，保留其他试验。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Lesson plan**，按 Esc 返回，核对操作结果是否保留。

恢复计数器初值，预览问候语默认值，再找回自己的问候语和计数。

`Reset counter` → `Preview default greeting` → `Recover my greeting` → `Restore local edits`

**UX.md**　`Preview default greeting` → `Starter · Good morning`　·　Undo / 返回　`Recover my greeting`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L169)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L219)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-svelte) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/svelte/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-tailwindcss"></a>

## Tailwind CSS · 响应式样式调试

**Inspect a responsive utility**　·　`Wide · 840 px` → `Three columns`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png" width="49%" align="top" alt="Tailwind CSS · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png" width="49%" align="top" alt="Tailwind CSS · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png" width="100%" align="top" alt="Tailwind CSS · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png" width="100%" align="top" alt="Tailwind CSS · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-tailwindcss)

</details>

Show a breakpoint ruler with the active utility. Moving the specimen across md must change both the rule and column count. 在网格上方标出断点和当前宽度，跨过 md 时核对生效类名和列数。

<details>
<summary>Try both pages · 试一试　Wide · 840 px</summary>

A layout author wants to predict exactly when one column becomes three.

网格对照等宽类名，拖动宽度时同步标出断点和生效规则。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Style rules**，按 Esc 返回，核对操作结果是否保留。

查看小屏离断点还有多远，转到宽屏，核对类名和断点差再缩回。

`Measure breakpoint` → `Wide · 840 px` → `Small · 360 px`

**UX.md**　`Measure breakpoint` → `408 px below md`　·　Undo / 返回　`Hide measurements`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L183)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L230)

[12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-tailwindcss) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/tailwindcss/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-vercel"></a>

## Vercel · 预览环境比对

**Compare preview deployments**　·　`Inspect previous` → `Commit 71cb`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design.png" width="49%" align="top" alt="Vercel · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png" width="49%" align="top" alt="Vercel · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design.png" width="100%" align="top" alt="Vercel · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png" width="100%" align="top" alt="Vercel · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-vercel)

</details>

Compare preview and production identifiers before requesting promotion. Keep the live target explicit even while inspecting a previous build. 对照环境和提交号，检查历史预览时保留生产目标，查看不会触发上线。

<details>
<summary>Try both pages · 试一试　Inspect previous</summary>

A deployer needs to inspect a prior preview without changing the live commit.

黑白层级突出环境与提交，预览和上线分离，切换版本后先核对目标。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project details**，按 Esc 返回，核对操作结果是否保留。

打开之前的构建并核对环境差异，退出预览后确认线上提交未变。

`Inspect previous` → `Compare environments` → `Close environment diff` → `Close preview`

**UX.md**　`Compare environments` → `Live · a15d`　·　Undo / 返回　`Close environment diff`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L192)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L245)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-vercel) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/vercel/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-vite"></a>

## Vite · 构建耗时分析

**Identify a slow build step**　·　`Inspect transform` → `plugin: styles`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design.png" width="49%" align="top" alt="Vite · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design-ux.png" width="49%" align="top" alt="Vite · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design.png" width="100%" align="top" alt="Vite · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design-ux.png" width="100%" align="top" alt="Vite · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-vite)

</details>

Normalize each build stage against total build time. Let developers inspect the longest stage without losing the relative cost. 以总构建耗时为分母换算各段占比，打开插件明细时保留比例。

<details>
<summary>Try both pages · 试一试　Inspect transform</summary>

A performance engineer must identify the dominant plugin by share and verify its absolute cost.

暗色分格按统一刻度展示耗时，键盘选中分段后核对插件与明细。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build inputs**，按 Esc 返回，核对操作结果是否保留。

切换耗时占比，查看转换插件，再换回毫秒核对真实耗时。

`Show time shares` → `Inspect transform` → `Use durations`

**UX.md**　`Show time shares` → `76.4%`　·　Undo / 返回　`Use durations`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L209)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L260)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-vite) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/vite/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-warp"></a>

## Warp · 历史命令复用

**Reuse a terminal command**　·　`Recall command` → `Awaiting review`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png" width="49%" align="top" alt="Warp · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png" width="49%" align="top" alt="Warp · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png" width="100%" align="top" alt="Warp · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png" width="100%" align="top" alt="Warp · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-warp)

</details>

Show a working-directory diff beside the recalled command. Keep the current path visible while the user edits, with execution separate. 把历史路径和当前路径并列核对，调回命令后只进入编辑，不执行。

<details>
<summary>Try both pages · 试一试　Recall command</summary>

A terminal user needs to verify the current working directory before reusing a test command.

暖灰终端按命令分块，历史记录先填入编辑区，检查当前路径后再运行。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Session details**，按 Esc 返回，核对操作结果是否保留。

找回命令，比对目录，清空提示行，确认没有新执行记录。

`Recall command` → `Compare folders` → `Hide folder diff` → `Clear prompt`

**UX.md**　`Compare folders` → `Directory changed`　·　Undo / 返回　`Hide folder diff`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L217)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L283)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-warp) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/warp/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
