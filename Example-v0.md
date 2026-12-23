[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# v0 · 生成页面迭代

**Iterate on a generated screen**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Landing page revisions**
>
> Review the landing page against earlier working revisions.

**Base example · 基础示例**　`Restore v1` → `v1 restored`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Project history
v3 · Build failed
v2 · Blue horizon
Return to v2
Terra
v1 restored · v2 retained
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/v0-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/v0/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L220)

[![v0 · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png)

**Visual reference · 视觉参考**　A single prompt and fine-edged white panels give the draft and its output separate frames.

## DESIGN.md + UX.md

Preview the restore target beside the working build. A failed build stays in history and previewing v1 never overwrites v2. 恢复前并排看目标版本和当前可用版本。失败构建留在历史里，预览不改工作版本。

**UX.md**　`Compare with v1` → `Restore target`　·　Undo / 返回　`Close comparison`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close comparison
v3 · Failed navigation build
Terra
Restore target · v1
Horizon
Last working build · v2
Active · v2
Restore v1
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/v0-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/v0/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L335)

[![v0 · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#v0`

Choose a version and reset before each action. Open **Revision notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Revision notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep a preview beside the request. Give each generation its own revision and let a user restore one without losing later drafts.

白色分栏并列需求和预览，生成失败保留已完成版本，恢复旧稿无需覆盖新稿。

**Trade-off · 取舍**　Overwriting the preview on every submission removes the basis for comparison.

**Check in your project · 项目验收**　Submit two revisions, fail a third and restore the first. The second remains available.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/v0.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L173) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

---

[← Together AI](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [VoltAgent →](https://github.com/Billy775326/frontend-md/wiki/Example-voltagent)
