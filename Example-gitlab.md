[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# GitLab · 流水线失败定位

**Locate a failed pipeline stage**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Pipeline #240**
>
> Review which jobs depend on the failed form test.

**Base example · 基础示例**　`Preview retry` → `3 jobs in scope`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Build ✓
→
Tests ×
→
Docs · Blocked
Package · Blocked
test:forms     failed
Expected input value to survive a retry
Cancel retry
3 jobs in scope
Tests, Docs and Package · Build will be reused.
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitlab-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/gitlab/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L50)

[![GitLab · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design.png)

**Visual reference · 视觉参考**　Square graphite sections and mono labels give stage names and identifiers distinct weight.

## DESIGN.md + UX.md

Trace the two blocked jobs back to Tests before retry. Explicitly exclude the successful build from the proposed run. 沿流水线查看阻塞依赖，重试预览列出下游任务并明确已成功的构建不重跑。

**UX.md**　`Trace blockers` → `Tests → Docs`　·　Undo / 返回　`Hide dependencies`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Build ✓
→
Tests ×
→
Docs · Blocked
Package · Blocked
test:forms     failed
Expected input value to survive a retry
Preview retry
No retry scheduled
Hide dependencies
Tests → Docs
Tests → Package
Build · Reused
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitlab-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/gitlab/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L75)

[![GitLab · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitlab-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#gitlab`

Choose a version and reset before each action. Open **Pipeline details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Pipeline details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Connect stages in order. Open the first failed job beside its dependencies and identify the retry scope.

方形阶段块串联依赖，失败项旁预览重试范围，避免误跑整个流水线。

**Trade-off · 取舍**　A single pipeline retry obscures which successful stages would repeat.

**Check in your project · 项目验收**　Select a failed job with two dependents. Preview exactly which jobs a retry includes.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/gitlab.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L229) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← GitHub](https://github.com/Billy775326/frontend-md/wiki/Example-github) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Jenkins →](https://github.com/Billy775326/frontend-md/wiki/Example-jenkins)
