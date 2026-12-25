**Replit · 在线工作区创建**

**Start a runnable workspace**　Keep the workspace identity next to a first-run log. On retry append the recovered port so a failed launch cannot look like a lost workspace. 按工作区查看首次运行记录，重试后追加新端口，区分环境就绪和应用启动。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　首次运行遇到端口占用。重新跑通后，请指出当前端口以及原来的工作区是否还在。

<a name="example-replit"></a>

**Same action · 同一步操作**　`Retry first run` → `Running on port 3000`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png" width="49%" align="top" alt="Replit · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png" width="49%" align="top" alt="Replit · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png" width="100%" align="top" alt="Replit · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png" width="100%" align="top" alt="Replit · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-replit)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Create a workspace**
>
> Start the local preview for a sample notebook service.

**Base example · 基础示例**　`Retry first run` → `Running on port 3000`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Notebook API
Workspace #8 · Ready
Template · Node server
workspace_8
Running on port 3000
Replay failure
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/replit/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replit-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L113)

**Visual reference · 视觉参考**　An illuminated prompt and orange actions stand out on cream, with peach tiles for starting points.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　橙色入口从模板创建工作区，区分环境就绪和首次运行，失败复用原环境。

**Same action · 同一步操作**　`Retry first run` → `Running on port 3000`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Workspace #8
Port 3001 busy
Port 3000 live
Notebook API
Workspace #8 · Ready
Template · Node server
workspace_8
Running on port 3000
Replay failure
Show launch history
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/replit/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replit-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L147)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A student needs to retry a busy port without creating a second development workspace.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#replit`

Reset before each trial. Keep the steps within a trial together. Open **Environment** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Environment**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　重试首次启动，检查两次端口记录，重现失败后核对环境编号。

`Retry first run` → `Show launch history` → `Replay failure`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L100)

**Separate trial · 重置后另试**

**UX.md**　`Show launch history` → `Attempt 1`　·　Undo / 返回　`Hide history`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Notebook API
Workspace #8 · Ready
Template · Node server
workspace_8
Port 3001 unavailable
Retry first run
Hide history
workspace_8
Attempt 1 · Port 3001 busy
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Retry boundary · 重试范围](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/retry.md)　Let the orange launch action progress from environment creation to first run. Rebuild only when the failing step actually invalidates the environment.

首跑失败复用环境，仅在环境失效时重建。

Let a template seed an editable project brief. Show setup progress separately from the first successful run.

**Trade-off · 取舍**　Using the same completion badge for provisioning and execution hides runtime failures.

**Check in your project · 项目验收**　Fail the initial run after setup and verify that retry reuses the workspace.

**Study prompt · 用户验证**　For hosted notebooks track kernel and cell separately. Ask whether workspace eight was rebuilt during the retry.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Raycast](https://github.com/Billy775326/frontend-md/wiki/Example-raycast) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-replit) · [Retool →](https://github.com/Billy775326/frontend-md/wiki/Example-retool)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/replit.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L269) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-replit)
