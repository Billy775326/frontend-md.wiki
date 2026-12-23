[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Superhuman · 收件箱快速处理

**Process an inbox**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/superhuman/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L293) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L155)

## DESIGN.md

**Visual reference · 视觉参考**　A violet introductory surface gives way to a quiet white reading area with restrained tabs.

The main task comes first. **Message details** follows below. 主任务在上，相关资料在页面下方。

[![Superhuman · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/superhuman/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L204)

**UX.md**　`Check All mail` → `All mail · North Studio`　·　Undo / 返回　`Back to invoices`

Expose the archived message in All mail even when the current invoice list is empty. Undo must restore its unread place. 归档后可在全部邮件中找回原信，列表清空时也保留撤销入口。

[![Superhuman · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/superhuman-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#superhuman`

`Archive` → `No invoices left`

Reset the UX version before trying the second image. **UX.md**　`Check All mail` → `All mail · North Studio`　·　Undo / 返回　`Back to invoices`

切换到第二版并重置，再按上面的操作复现右图。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the active message readable while offering keyboard archive and an immediate undo near the count.

浅色阅读面保留当前邮件，快捷归档后即使列表为空也能撤销。

**Trade-off · 取舍**　Persistent action strips on every message interrupt scanning sender and subject.

**Check in your project · 项目验收**　Archive the last filtered message and undo from the empty state. Restore the original selection.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/superhuman.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Storybook](https://github.com/Billy775326/frontend-md/wiki/Example-storybook) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Svelte →](https://github.com/Billy775326/frontend-md/wiki/Example-svelte)
