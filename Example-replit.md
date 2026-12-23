[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Replit · 在线工作区创建

**Start a runnable workspace**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replit-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/replit/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L113)

[![Replit · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png)

**Visual reference · 视觉参考**　An illuminated prompt and orange actions stand out on cream, with peach tiles for starting points.

## DESIGN.md + UX.md

Keep the workspace identity next to a first-run log. On retry append the recovered port so a failed launch cannot look like a lost workspace. 按工作区查看首次运行记录，重试后追加新端口，区分环境就绪和应用启动。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replit-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/replit/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L147)

[![Replit · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#replit`

Choose a version and reset before each action. Open **Environment** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Environment**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Let a template seed an editable project brief. Show setup progress separately from the first successful run.

橙色入口从模板创建工作区，区分环境就绪和首次运行，失败复用原环境。

**Trade-off · 取舍**　Using the same completion badge for provisioning and execution hides runtime failures.

**Check in your project · 项目验收**　Fail the initial run after setup and verify that retry reuses the workspace.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/replit.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L269) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Raycast](https://github.com/Billy775326/frontend-md/wiki/Example-raycast) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Retool →](https://github.com/Billy775326/frontend-md/wiki/Example-retool)
