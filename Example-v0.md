**v0 · 生成页面迭代**

**Iterate on a generated screen**　Preview the restore target beside the working build. A failed build stays in history and previewing v1 never overwrites v2. 恢复前并排看目标版本和当前可用版本。失败构建留在历史里，预览不改工作版本。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　最新生成失败，客户想先看旧版再回到最近的可用版本。还有哪些工作可以找回？

<a name="example-v0"></a>

**Same action · 同一步操作**　`Restore v1` → `v1 restored`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png" width="49%" align="top" alt="v0 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png" width="49%" align="top" alt="v0 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png" width="100%" align="top" alt="v0 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png" width="100%" align="top" alt="v0 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-v0)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/v0/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/v0-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L220)

**Visual reference · 视觉参考**　A single prompt and fine-edged white panels give the draft and its output separate frames.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白色分栏并列需求和预览，生成失败保留已完成版本，恢复旧稿无需覆盖新稿。

**Same action · 同一步操作**　`Restore v1` → `v1 restored`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
v3 failed
v1 restored
v2 available
Compare with v1
v3 · Failed navigation build
Project history
v3 · Build failed
v2 · Blue horizon
Return to v2
Terra
v1 restored · v2 retained
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/v0/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/v0-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L335)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A product owner needs to recover an earlier working preview without treating a failed build as the current version.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#v0`

Reset before each trial. Keep the steps within a trial together. Open **Revision notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Revision notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　比较可用版本，恢复 v1，切回 v2，确认失败的 v3 仍有记录。

`Compare with v1` → `Restore v1` → `Return to v2`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L194)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Selection and detail · 选中与详情](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/inspector.md)　Keep the last working preview beside the prompt. When a draft becomes collaborative, open the revision as a copy before offering a restore.

生成失败仍能查看上版。多人改稿先还原到副本。

Keep a preview beside the request. Give each generation its own revision and let a user restore one without losing later drafts.

**Trade-off · 取舍**　Overwriting the preview on every submission removes the basis for comparison.

**Check in your project · 项目验收**　Submit two revisions, fail a third and restore the first. The second remains available.

**Study prompt · 用户验证**　For site revisions distinguish draft recovery from publication. Ask which version a visitor would see and record any assumed deployment.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Together AI](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-v0) · [VoltAgent →](https://github.com/Billy775326/frontend-md/wiki/Example-voltagent)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/v0.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L173) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

[↑ Compare · 返回对照图](#user-content-example-v0)
