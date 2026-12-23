[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Replicate · 推理结果复现

**Reproduce an inference result**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Reproduce a run**
>
> Recreate the selected render before experimenting with its inputs.

**Base example · 基础示例**　`Change seed to 92` → `Unsaved seed 92`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Run 17
Generated with seed 41
Unsaved seed 92
Revert to 41
Reproduce the saved output
model: ridge:v3
seed: 41
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replicate-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/replicate/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L184)

[![Replicate · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png)

**Visual reference · 视觉参考**　Warm paper, monospaced code wells and square example images make parameters and outputs easy to pair.

## DESIGN.md + UX.md

Keep the saved run immutable. Compare pending parameters against the snapshot and flag exactly what a new run would change. 把已生成图片的参数锁定为快照，调整种子后可逐项比较，恢复后差异归零。

**UX.md**　`Diff parameters` → `No changes`　·　Undo / 返回　`Close diff`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Run 17
Generated with seed 41
Seed 41
Change seed to 92
Reproduce the saved output
model: ridge:v3
seed: 41
Close diff
Run 17 · Read only
No changes · seed 41
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replicate-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/replicate/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L285)

[![Replicate · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#replicate`

Choose a version and reset before each action. Open **Run details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Run details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Bind each preview to a frozen input snapshot. Offer a copyable invocation for that snapshot and mark subsequent edits as pending.

代码框绑定图片生成时的参数快照，更改种子后仍能复现旧结果。

**Trade-off · 取舍**　A live code block bound only to current controls can misrepresent an earlier result.

**Check in your project · 项目验收**　Change the seed after generation. Copying the previous run still yields its original seed and version.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/replicate.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L149) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Perplexity](https://github.com/Billy775326/frontend-md/wiki/Example-perplexity) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Runway →](https://github.com/Billy775326/frontend-md/wiki/Example-runwayml)
