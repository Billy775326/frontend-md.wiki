**Cursor · 代码补丁审查**

**Review a suggested patch**　Make the unit edit independently rejectable. Recompute pending edits per hunk so accepting a size change cannot silently change the unit. 逐块处理建议，拒绝单位修改后仍能采纳尺寸修改，计数跟随两项决定。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　只接受数值整理，保留相对单位。撤销数值改动后，单位还受你刚才的选择控制吗？

<a name="example-cursor"></a>

**Same action · 同一步操作**　`Accept first change` → `1 remaining`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png" width="49%" align="top" alt="Cursor · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png" width="49%" align="top" alt="Cursor · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png" width="100%" align="top" alt="Cursor · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png" width="100%" align="top" alt="Cursor · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-cursor)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Review suggested edits**
>
> Review spacing changes in the typography helper.

**Base example · 基础示例**　`Accept first change` → `1 remaining`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
format.ts
1 remaining
✓ const size = 12
Undo first change
− const unit = "em"
+ const unit = "px"
Second change · Pending
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cursor/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cursor-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L11)

**Visual reference · 视觉参考**　Warm cream and soft near-black type leave contrast available for code changes.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖白背景弱化未改行，按差异块采纳或拒绝，避免整文件替换。

**Same action · 同一步操作**　`Accept first change` → `1 remaining`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
size: 12em  /* unit change pending */
format.ts
1 remaining
✓ const size = 12
Undo first change
− const unit = "em"
+ const unit = "px"
Second change · Pending
Reject unit change
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/cursor/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cursor-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L16)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A developer accepts a numeric cleanup but must keep relative units in a stylesheet.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cursor`

Reset before each trial. Keep the steps within a trial together. Open **File outline** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **File outline**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　拒绝单位修改，采纳数字修改，撤销数字后核对单位仍为 em。

`Reject unit change` → `Accept first change` → `Undo first change`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L10)

**Separate trial · 重置后另试**

**UX.md**　`Reject unit change` → `Unit retained`　·　Undo / 返回　`Reopen unit suggestion`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
format.ts
1 suggestion
− const size = 10
+ const size = 12
Accept first change
− const unit = "em"
+ const unit = "px"
Unit retained · em
Reopen unit suggestion
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Offer apply inside the warm diff hunk. Couple related changes when accepting just one would leave an unresolved reference.

按差异块采纳，相互依赖的修改需成组检查。

Keep unchanged lines quiet. Let the reviewer accept a hunk in place and inspect the remaining diff.

**Trade-off · 取舍**　A single full-file replacement hides unrelated edits.

**Check in your project · 项目验收**　Reject one of two hunks and verify that only the accepted lines change.

**Study prompt · 用户验证**　Apply to translation segments with stable IDs. Inspect the final file for an accidental unit replacement.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Bitbucket](https://github.com/Billy775326/frontend-md/wiki/Example-bitbucket) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-cursor) · [Expo →](https://github.com/Billy775326/frontend-md/wiki/Example-expo)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/cursor.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L205) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-cursor)
