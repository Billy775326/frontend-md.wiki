[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Warp · 历史命令复用

**Reuse a terminal command**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Command history**
>
> Review a command from a previous project before using it here.

**Base example · 基础示例**　`Recall command` → `Awaiting review`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
~/projects/atlas   $ npm test
24 passed
Current · ~/projects/shore
Clear prompt
Editable prompt · npm test
Awaiting review · Nothing executed
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/warp-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/warp/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L217)

[![Warp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png)

**Visual reference · 视觉参考**　Warm charcoal and clean sans labels distinguish terminal context from dense command output.

## DESIGN.md + UX.md

Show a working-directory diff beside the recalled command. Keep the current path visible while the user edits, with execution separate. 把历史路径和当前路径并列核对，调回命令后只进入编辑，不执行。

**UX.md**　`Compare folders` → `Directory changed`　·　Undo / 返回　`Hide folder diff`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
~/projects/atlas   $ npm test
24 passed
Current · ~/projects/shore
Recall command
Select a past command to edit it here.
Hide folder diff
Directory changed
History   ~/projects/atlas
Current   ~/projects/shore
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/warp-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/warp/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L283)

[![Warp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#warp`

Choose a version and reset before each action. Open **Session details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Session details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep command and output in a block. Copy a prior command into an editable prompt showing the current directory.

暖灰终端按命令分块，历史记录先填入编辑区，检查当前路径后再运行。

**Trade-off · 取舍**　Executing immediately from history could affect a different directory.

**Check in your project · 项目验收**　Recall a command after changing directories. It remains unexecuted and shows the current path.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/warp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L333) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Vite](https://github.com/Billy775326/frontend-md/wiki/Example-vite) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)
