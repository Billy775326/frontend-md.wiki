[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# GitHub · 问题讨论追踪

**Follow an issue thread**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/github/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L221) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L34)

## DESIGN.md

**Visual reference · 视觉参考**　Fine grid lines frame both bright and dark sections without heavy containers.

The main task comes first. **Issue details** follows below. 主任务在上，相关资料在页面下方。

[![GitHub · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/github/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L55)

**UX.md**　`Jump to Jo` → `Linked reply`　·　Undo / 返回　`Return to thread`

Keep the parent question in the timeline when jumping to the last reply. Unfold only this thread and mark the destination. 从讨论串直达最后一条回复，自动展开父级并标记落点，返回后恢复原展开状态。

[![GitHub · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#github`

`Reveal 2 replies` → `Comment 18`

Reset the UX version before trying the second image. **UX.md**　`Jump to Jo` → `Linked reply`　·　Undo / 返回　`Return to thread`

切换到第二版并重置，再按上面的操作复现右图。打开 **Issue details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Align comments along one timeline. Link directly to a comment and collapse resolved tangents in place.

细线组织讨论时间轴，直达已折叠回复时展开上下文，避免多层滚动。

**Trade-off · 取舍**　Independent cards with their own scrolling fragment the conversation.

**Check in your project · 项目验收**　Open a link inside a collapsed discussion. Reveal the target and retain surrounding replies.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/github.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Expo](https://github.com/Billy775326/frontend-md/wiki/Example-expo) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [GitLab →](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab)
