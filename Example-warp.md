**Warp · 历史命令复用**

**Reuse a terminal command**　Show a working-directory diff beside the recalled command. Keep the current path visible while the user edits, with execution separate. 把历史路径和当前路径并列核对，调回命令后只进入编辑，不执行。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　想借用上次的测试命令。上次的通过结果属于哪个目录？现在执行会作用在哪里？

<a name="example-warp"></a>

**Same action · 同一步操作**　`Recall command` → `Awaiting review`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png" width="49%" align="top" alt="Warp · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png" width="49%" align="top" alt="Warp · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design.png" width="100%" align="top" alt="Warp · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-design-ux.png" width="100%" align="top" alt="Warp · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-warp)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/warp/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/warp-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L217)

**Visual reference · 视觉参考**　Warm charcoal and clean sans labels distinguish terminal context from dense command output.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖灰终端按命令分块，历史记录先填入编辑区，检查当前路径后再运行。

**Same action · 同一步操作**　`Recall command` → `Awaiting review`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
History · atlas
Review · shore
Not executed
~/projects/atlas   $ npm test
24 passed
Current · ~/projects/shore
Clear prompt
Editable prompt · npm test
Awaiting review · Nothing executed
Compare folders
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/warp/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/warp-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L283)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A terminal user needs to verify the current working directory before reusing a test command.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#warp`

Reset before each trial. Keep the steps within a trial together. Open **Session details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Session details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　找回命令，比对目录，清空提示行，确认没有新执行记录。

`Recall command` → `Compare folders` → `Hide folder diff` → `Clear prompt`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L181)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Let a history block populate the warm terminal editor. A different working directory calls for a visible path check before execution.

历史命令先回填，路径变化先核对工作目录。

Keep command and output in a block. Copy a prior command into an editable prompt showing the current directory.

**Trade-off · 取舍**　Executing immediately from history could affect a different directory.

**Check in your project · 项目验收**　Recall a command after changing directories. It remains unexecuted and shows the current path.

**Study prompt · 用户验证**　For query history emphasize the active database. Ask which workspace produced the prior result and watch for accidental execution.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Vite](https://github.com/Billy775326/frontend-md/wiki/Example-vite) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-warp)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/warp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L333) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-warp)
