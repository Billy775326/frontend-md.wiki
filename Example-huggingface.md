**Hugging Face · 模型仓库选型**

**Select a model repository**　Disambiguate identical model slugs with a revision-pinned import preview. Refresh owner, revision and license as a unit. 导入预览把所有者和版本绑定，切换同名模型时一起更新许可和引用。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　同事只说要 atlas。把 field 维护的那一版交给他，他能否准确复现你的选择？

<a name="example-huggingface"></a>

**Same action · 同一步操作**　`field/atlas` → `field/atlas@b22`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png" width="49%" align="top" alt="Hugging Face · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png" width="49%" align="top" alt="Hugging Face · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png" width="100%" align="top" alt="Hugging Face · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png" width="100%" align="top" alt="Hugging Face · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-huggingface)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Model explorer**
>
> Choose a published revision for an offline evaluation.

**Base example · 基础示例**　`field/atlas` → `field/atlas@b22`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
studio/atlas
field/atlas
Text classification
MIT
Pinned model reference
field/atlas@b22
Owner / repository @ revision
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/huggingface/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/huggingface-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L53)

**Visual reference · 视觉参考**　Monospaced repository names, compact gray hierarchy and strong black controls favor precise scanning.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　等宽仓库名连同所有者和版本展示，复制时保留完整标识，防止同名误选。

**Same action · 同一步操作**　`field/atlas` → `field/atlas@b22`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
studio/atlas
field/atlas
Text classification
MIT
Pinned model reference
field/atlas@b22
Owner
field
Revision
b22
License
MIT
Owner / repository @ revision
Preview pinned import
Pinned to this revision
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/huggingface/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/huggingface-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L102)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An ML engineer needs a reproducible import for one of two identically named classification models.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#huggingface`

Reset before each trial. Keep the steps within a trial together. Open **Evaluation brief** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Evaluation brief**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　预览导入，切换到 field 所有者，核对修订，再切回原仓库。

`Preview pinned import` → `field/atlas` → `studio/atlas`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L57)

**Separate trial · 重置后另试**

**UX.md**　`Preview pinned import` → `revision="a19"`　·　Undo / 返回　`Close import`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
studio/atlas
field/atlas
Text classification
Apache-2.0
Pinned model reference
studio/atlas@a19
Owner / repository @ revision
Close import
Pinned to this revision
load("studio/atlas", revision="a19")
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Put copy beside the monospace owner, repository and revision. When the destination follows a moving branch, label that choice separately from the pinned reference.

复制时带命名空间与修订号，跟随分支另选。

Keep namespace, license, task and revision visible together. Pin the revision beside the copy action.

**Trade-off · 取舍**　Logo-led cards obscure differences between similarly named forks.

**Check in your project · 项目验收**　Choose two repositories with the same short name and verify the copied reference includes the correct owner and revision.

**Study prompt · 用户验证**　Pin a package registry entry to namespace and digest. A correct model name with the wrong owner still fails the handoff.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Gemini](https://github.com/Billy775326/frontend-md/wiki/Example-gemini) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-huggingface) · [Jobright →](https://github.com/Billy775326/frontend-md/wiki/Example-jobright)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/huggingface.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L69) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

[↑ Compare · 返回对照图](#user-content-example-huggingface)
