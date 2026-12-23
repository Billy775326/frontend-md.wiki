[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Bitbucket · 合并前审核

**Approve a code change**

**给参与者的任务**　同事昨天同意了一个超时值。今天又推了一次提交，这份同意还覆盖当前值吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A reviewer needs to know whether an approval still covers a changed timeout.

**体验目标**　蓝色主操作绑定具体修订，差异区始终显示目标分支，新提交使旧确认失效。

Both images show the result of **Load new revision**. 两版在同一步截图，其他操作见下方试走路径。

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

**Same action · 同一步操作**　`Load new revision` → `Approval required`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Timeout since approval
45
90
Target · main
Revision 8
@@ settings.ts
- const timeout = 30
+ const timeout = 90
Approval required · Review the new timeout.
Compare revision 7
Compare approved value
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bitbucket-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/bitbucket/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L1)

[![Bitbucket · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bitbucket-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bitbucket`

Reset before each trial. Keep the steps within a trial together. Open **Change details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Change details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　载入新修订，对照已批的 45，再回到修订七确认批准边界。

`Load new revision` → `Compare approved value` → `Compare revision 7`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L1)

**Separate trial · 重置后另试**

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

## Review · 设计评审

Keep the target branch and revision above the diff. Place approval after review with unresolved comments in reach.

**Trade-off · 取舍**　An approval button on every file suggests a misleading scope.

**Check in your project · 项目验收**　Replace the revision while reviewing. The old approval cannot silently apply to new code.

**Study prompt · 用户验证**　For a contract bind signatures to a revision. Record any assumption that approving 45 also approved 90.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/bitbucket.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L197) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Cursor →](https://github.com/Billy775326/frontend-md/wiki/Example-cursor)
