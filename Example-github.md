[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# GitHub · 问题讨论追踪

**Follow an issue thread**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Issue #62 · Keyboard support**
>
> Follow the accessibility discussion on the task list.

**Base example · 基础示例**　`Reveal 2 replies` → `Comment 18`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Mira · Maintainer
Can we keep the focus on the same row?
Collapse resolved thread
Comment 17 · Eli
Restored focus by record ID.
Comment 18 · Jo
Verified in the filtered list.
Next topic · Narrow layouts
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/github-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/github/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L34)

[![GitHub · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design.png)

**Visual reference · 视觉参考**　Fine grid lines frame both bright and dark sections without heavy containers.

## DESIGN.md + UX.md

Keep the parent question in the timeline when jumping to the last reply. Unfold only this thread and mark the destination. 从讨论串直达最后一条回复，自动展开父级并标记落点，返回后恢复原展开状态。

**UX.md**　`Jump to Jo` → `Linked reply`　·　Undo / 返回　`Return to thread`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Return to thread
Mira · Maintainer
Can we keep the focus on the same row?
Comment 17 · Eli
Restored focus by record ID.
Linked reply · Comment 18 · Jo
Verified in the filtered list.
Next topic · Narrow layouts
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/github-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/github/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L55)

[![GitHub · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/github-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#github`

Choose a version and reset before each action. Open **Issue details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Issue details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Align comments along one timeline. Link directly to a comment and collapse resolved tangents in place.

细线组织讨论时间轴，直达已折叠回复时展开上下文，避免多层滚动。

**Trade-off · 取舍**　Independent cards with their own scrolling fragment the conversation.

**Check in your project · 项目验收**　Open a link inside a collapsed discussion. Reveal the target and retain surrounding replies.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/github.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L221) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Expo](https://github.com/Billy775326/frontend-md/wiki/Example-expo) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [GitLab →](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab)
