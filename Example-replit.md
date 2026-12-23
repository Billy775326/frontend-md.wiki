[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Replit · 在线工作区创建

**Start a runnable workspace**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/replit/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L269) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L113)

## DESIGN.md

**Visual reference · 视觉参考**　An illuminated prompt and orange actions stand out on cream, with peach tiles for starting points.

The main task comes first. **Environment** follows below. 主任务在上，相关资料在页面下方。

[![Replit · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/replit/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L147)

**UX.md**　`Show launch history` → `Attempt 1`　·　Undo / 返回　`Hide history`

Keep the workspace identity next to a first-run log. On retry append the recovered port so a failed launch cannot look like a lost workspace. 按工作区查看首次运行记录，重试后追加新端口，区分环境就绪和应用启动。

[![Replit · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replit-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#replit`

`Retry first run` → `Running on port 3000`

Reset the UX version before trying the second image. **UX.md**　`Show launch history` → `Attempt 1`　·　Undo / 返回　`Hide history`

切换到第二版并重置，再按上面的操作复现右图。打开 **Environment**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Let a template seed an editable project brief. Show setup progress separately from the first successful run.

橙色入口从模板创建工作区，区分环境就绪和首次运行，失败复用原环境。

**Trade-off · 取舍**　Using the same completion badge for provisioning and execution hides runtime failures.

**Check in your project · 项目验收**　Fail the initial run after setup and verify that retry reuses the workspace.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/replit.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Raycast](https://github.com/Billy775326/frontend-md/wiki/Example-raycast) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Retool →](https://github.com/Billy775326/frontend-md/wiki/Example-retool)
