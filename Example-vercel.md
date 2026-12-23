[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Vercel · 预览环境比对

**Compare preview deployments**

**给参与者的任务**　想核对上一个导航修复，又不能影响访客。此刻访客看到的提交和你查看的是同一个吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A deployer needs to inspect a prior preview without changing the live commit.

**体验目标**　黑白层级突出环境与提交，预览和上线分离，切换版本后先核对目标。

Both images show the result of **Inspect previous**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Preview deployments**
>
> Review previews without changing the live deployment.

**Base example · 基础示例**　`Inspect previous` → `Commit 71cb`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Source | Build | Environment
main | a15d | Production
fix/nav | 71cb | Preview
Close preview
Commit 71cb
Preview → Production · Review required before promotion
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vercel-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/vercel/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L192)

[![Vercel · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design.png)

**Visual reference · 视觉参考**　A monochrome structure gives strong hierarchy to environment labels with limited gradient emphasis.

## DESIGN.md + UX.md

Compare preview and production identifiers before requesting promotion. Keep the live target explicit even while inspecting a previous build. 对照环境和提交号，检查历史预览时保留生产目标，查看不会触发上线。

**Same action · 同一步操作**　`Inspect previous` → `Commit 71cb`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Production
a15d
Reviewing
71cb
Promotion
None
Compare environments
Source | Build | Environment
main | a15d | Production
fix/nav | 71cb | Preview
Close preview
Commit 71cb
Preview → Production · Review required before promotion
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vercel-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/vercel/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L245)

[![Vercel · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#vercel`

Reset before each trial. Keep the steps within a trial together. Open **Project details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　打开之前的构建并核对环境差异，退出预览后确认线上提交未变。

`Inspect previous` → `Compare environments` → `Close environment diff` → `Close preview`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L159)

**Separate trial · 重置后另试**

**UX.md**　`Compare environments` → `Live · a15d`　·　Undo / 返回　`Close environment diff`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close environment diff
Live · a15d
main / a15d ← fix/nav / 71cb
Review only
Source | Build | Environment
main | a15d | Production
fix/nav | 71cb | Preview
Inspect previous
Production is unchanged
~~~

</details>

## Review · 设计评审

Keep branch, commit and destination beside each preview link. Isolate promotion behind a target review.

**Trade-off · 取舍**　Identical preview and promotion buttons invite mistakes between environments.

**Check in your project · 项目验收**　Select an older preview and verify its own commit and destination appear before promotion.

**Study prompt · 用户验证**　For staged content separate a preview link from publication. Record any mistaken report that the live commit changed.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/vercel.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L317) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Tailwind CSS](https://github.com/Billy775326/frontend-md/wiki/Example-tailwindcss) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Vite →](https://github.com/Billy775326/frontend-md/wiki/Example-vite)
