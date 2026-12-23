[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Hugging Face · 模型仓库选型

**Select a model repository**

**给参与者的任务**　同事只说要 atlas。把 field 维护的那一版交给他，他能否准确复现你的选择？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　An ML engineer needs a reproducible import for one of two identically named classification models.

**体验目标**　等宽仓库名连同所有者和版本展示，复制时保留完整标识，防止同名误选。

Both images show the result of **field/atlas**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/huggingface-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/huggingface/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L53)

[![Hugging Face · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png)

**Visual reference · 视觉参考**　Monospaced repository names, compact gray hierarchy and strong black controls favor precise scanning.

## DESIGN.md + UX.md

Disambiguate identical model slugs with a revision-pinned import preview. Refresh owner, revision and license as a unit. 导入预览把所有者和版本绑定，切换同名模型时一起更新许可和引用。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/huggingface-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/huggingface/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L102)

[![Hugging Face · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#huggingface`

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

## Review · 设计评审

Keep namespace, license, task and revision visible together. Pin the revision beside the copy action.

**Trade-off · 取舍**　Logo-led cards obscure differences between similarly named forks.

**Check in your project · 项目验收**　Choose two repositories with the same short name and verify the copied reference includes the correct owner and revision.

**Study prompt · 用户验证**　Pin a package registry entry to namespace and digest. A correct model name with the wrong owner still fails the handoff.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/huggingface.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L69) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

---

[← Gemini](https://github.com/Billy775326/frontend-md/wiki/Example-gemini) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Jobright →](https://github.com/Billy775326/frontend-md/wiki/Example-jobright)
