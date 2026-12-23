[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Cursor · 代码补丁审查

**Review a suggested patch**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cursor-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cursor/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L11)

[![Cursor · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)

**Visual reference · 视觉参考**　Warm cream and soft near-black type leave contrast available for code changes.

## DESIGN.md + UX.md

Make the unit edit independently rejectable. Recompute pending edits per hunk so accepting a size change cannot silently change the unit. 逐块处理建议，拒绝单位修改后仍能采纳尺寸修改，计数跟随两项决定。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cursor-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/cursor/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L16)

[![Cursor · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cursor`

Choose a version and reset before each action. Open **File outline** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **File outline**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep unchanged lines quiet. Let the reviewer accept a hunk in place and inspect the remaining diff.

暖白背景弱化未改行，按差异块采纳或拒绝，避免整文件替换。

**Trade-off · 取舍**　A single full-file replacement hides unrelated edits.

**Check in your project · 项目验收**　Reject one of two hunks and verify that only the accepted lines change.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/cursor.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L205) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Bitbucket](https://github.com/Billy775326/frontend-md/wiki/Example-bitbucket) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Expo →](https://github.com/Billy775326/frontend-md/wiki/Example-expo)
