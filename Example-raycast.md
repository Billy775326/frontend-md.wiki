**Raycast · 键盘命令启动**

**Launch a keyboard command**　Resolve the ambiguous query before running a command. Let the calculator preview replace the calendar result without opening either application. 搜索结果可直接切换到计算器预览，回到日历后再执行，避免误开应用。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　输入 cal 后想先算一个数，再去日历看安排。哪些动作真的打开了应用？

<a name="example-raycast"></a>

**Same action · 同一步操作**　`Open calendar` → `Calendar opened`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png" width="49%" align="top" alt="Raycast · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png" width="49%" align="top" alt="Raycast · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design.png" width="100%" align="top" alt="Raycast · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/raycast-design-ux.png" width="100%" align="top" alt="Raycast · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-raycast)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/raycast/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/raycast-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L102)

**Visual reference · 视觉参考**　Thin dark frames and compact command cards put the query and results in one small area.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色命令面板聚焦搜索，键盘选择与执行对象一致，危险命令单独确认。

**Same action · 同一步操作**　`Open calendar` → `Calendar opened`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Workspace / Personal
Calendar opened
Friday · 09:30 Stand-up
Return to commands
Preview calculator
Return to commands to reuse the cal query.
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/raycast/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/raycast-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L127)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A keyboard user searching for cal wants to disambiguate a utility from a calendar before launch.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#raycast`

Reset before each trial. Keep the steps within a trial together. Open **Command details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Command details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　预览计算器，返回候选，打开日历，再回到原搜索。

`Preview calculator` → `Back to matches` → `Open calendar` → `Return to commands`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L87)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Temporary dialog · 临时弹窗](https://github.com/Billy775326/frontend-md/blob/main/patterns/overlays/dialog.md)　Keep the active command adjacent to search for rapid keyboard execution. For destructive commands, name the exact target before accepting another Enter.

搜索框旁标明当前命令，危险操作另核对目标。

Focus search immediately. Show the highlighted action and shortcut together, with a second decision for destructive commands.

**Trade-off · 取舍**　A nested toolbar forces a pointer detour for common commands.

**Check in your project · 项目验收**　Filter, move down twice and press Enter. Only the highlighted command is chosen and Escape returns focus.

**Study prompt · 用户验证**　In a desktop launcher separate preview from execution. Ask how many apps were opened and count launches of the wrong match.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Nuxt](https://github.com/Billy775326/frontend-md/wiki/Example-nuxt) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-raycast) · [Replit →](https://github.com/Billy775326/frontend-md/wiki/Example-replit)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/raycast.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L261) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-raycast)
