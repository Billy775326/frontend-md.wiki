[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Bitbucket · 合并前审核

**Approve a code change**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Review change #48**
>
> Check a timeout adjustment against the approved revision.

**Base example · 基础示例**　`Load new revision` → `Approval required`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Target · main
Revision 8
@@ settings.ts
- const timeout = 30
+ const timeout = 90
Approval required · Review the new timeout.
Compare revision 7
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bitbucket-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/bitbucket/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L1)

[![Bitbucket · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design.png)

**Visual reference · 视觉参考**　Saturated blue on white singles out a decision. Framed screenshots suggest a bounded comparison area.

## DESIGN.md + UX.md

Compare the active timeout against the approved revision, with the target branch above the diff. Invalidate approval if the inspected value changes. 把当前超时值跟已批修订对齐，加载新提交后显示净变化和失效的审批。

**UX.md**　`Compare approved value` → `Approved baseline · 45`　·　Undo / 返回　`Close comparison`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Target · main
Revision 7
@@ settings.ts
- const timeout = 30
+ const timeout = 45
Approved · Revision 7
Load new revision
Close comparison
Approved baseline · 45
45 → 45   No change
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bitbucket-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/bitbucket/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L1)

[![Bitbucket · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bitbucket`

Choose a version and reset before each action. Open **Change details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Change details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the target branch and revision above the diff. Place approval after review with unresolved comments in reach.

蓝色主操作绑定具体修订，差异区始终显示目标分支，新提交使旧确认失效。

**Trade-off · 取舍**　An approval button on every file suggests a misleading scope.

**Check in your project · 项目验收**　Replace the revision while reviewing. The old approval cannot silently apply to new code.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/bitbucket.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L197) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Cursor →](https://github.com/Billy775326/frontend-md/wiki/Example-cursor)
