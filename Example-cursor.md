[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Cursor · 代码补丁审查

**Review a suggested patch**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cursor/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L205) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L11)

## DESIGN.md

**Visual reference · 视觉参考**　Warm cream and soft near-black type leave contrast available for code changes.

The main task comes first. **File outline** follows below. 主任务在上，相关资料在页面下方。

[![Cursor · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/cursor/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L16)

**UX.md**　`Reject unit change` → `Unit retained`　·　Undo / 返回　`Reopen unit suggestion`

Make the unit edit independently rejectable. Recompute pending edits per hunk so accepting a size change cannot silently change the unit. 逐块处理建议，拒绝单位修改后仍能采纳尺寸修改，计数跟随两项决定。

[![Cursor · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cursor`

`Accept first change` → `1 remaining`

Reset the UX version before trying the second image. **UX.md**　`Reject unit change` → `Unit retained`　·　Undo / 返回　`Reopen unit suggestion`

切换到第二版并重置，再按上面的操作复现右图。打开 **File outline**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep unchanged lines quiet. Let the reviewer accept a hunk in place and inspect the remaining diff.

暖白背景弱化未改行，按差异块采纳或拒绝，避免整文件替换。

**Trade-off · 取舍**　A single full-file replacement hides unrelated edits.

**Check in your project · 项目验收**　Reject one of two hunks and verify that only the accepted lines change.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/cursor.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Bitbucket](https://github.com/Billy775326/frontend-md/wiki/Example-bitbucket) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Expo →](https://github.com/Billy775326/frontend-md/wiki/Example-expo)
