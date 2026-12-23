[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Vercel · 预览环境比对

**Compare preview deployments**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vercel-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/vercel/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L245)

[![Vercel · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vercel-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#vercel`

Choose a version and reset before each action. Open **Project details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Project details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep branch, commit and destination beside each preview link. Isolate promotion behind a target review.

黑白层级突出环境与提交，预览和上线分离，切换版本后先核对目标。

**Trade-off · 取舍**　Identical preview and promotion buttons invite mistakes between environments.

**Check in your project · 项目验收**　Select an older preview and verify its own commit and destination appear before promotion.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/vercel.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L317) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Tailwind CSS](https://github.com/Billy775326/frontend-md/wiki/Example-tailwindcss) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Vite →](https://github.com/Billy775326/frontend-md/wiki/Example-vite)
