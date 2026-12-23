[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Raycast · 键盘命令启动

**Launch a keyboard command**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Quick actions**
>
> Find the right command by name and return to your workspace.

**Base example · 基础示例**　`Open calendar` → `Calendar opened`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Workspace / Personal
Calendar opened
Friday · 09:30 Stand-up
Return to commands
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/raycast-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/raycast/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L102)

[![Raycast · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png)

**Visual reference · 视觉参考**　Thin dark frames and compact command cards put the query and results in one small area.

## DESIGN.md + UX.md

Resolve the ambiguous query before running a command. Let the calculator preview replace the calendar result without opening either application. 搜索结果可直接切换到计算器预览，回到日历后再执行，避免误开应用。

**UX.md**　`Preview calculator` → `Calculator · Local`　·　Undo / 返回　`Back to matches`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Workspace / Personal · cal
Calculator · Local
12 + 24 = 36
Back to matches
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/raycast-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/raycast/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L127)

[![Raycast · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#raycast`

Choose a version and reset before each action. Open **Command details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Command details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Focus search immediately. Show the highlighted action and shortcut together, with a second decision for destructive commands.

深色命令面板聚焦搜索，键盘选择与执行对象一致，危险命令单独确认。

**Trade-off · 取舍**　A nested toolbar forces a pointer detour for common commands.

**Check in your project · 项目验收**　Filter, move down twice and press Enter. Only the highlighted command is chosen and Escape returns focus.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/raycast.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L261) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Nuxt](https://github.com/Billy775326/frontend-md/wiki/Example-nuxt) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Replit →](https://github.com/Billy775326/frontend-md/wiki/Example-replit)
