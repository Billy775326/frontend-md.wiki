**Replicate · 推理结果复现**

**Reproduce an inference result**　Keep the saved run immutable. Compare pending parameters against the snapshot and flag exactly what a new run would change. 把已生成图片的参数锁定为快照，调整种子后可逐项比较，恢复后差异归零。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　你改了下次实验的种子，但同事想重现已经保存的那幅山景。该把哪套参数发给他？

<a name="example-replicate"></a>

**Same action · 同一步操作**　`Change seed to 92` → `Unsaved seed 92`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png" width="49%" align="top" alt="Replicate · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png" width="49%" align="top" alt="Replicate · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png" width="100%" align="top" alt="Replicate · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png" width="100%" align="top" alt="Replicate · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-replicate)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/replicate/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replicate-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L184)

**Visual reference · 视觉参考**　Warm paper, monospaced code wells and square example images make parameters and outputs easy to pair.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　代码框绑定图片生成时的参数快照，更改种子后仍能复现旧结果。

**Same action · 同一步操作**　`Change seed to 92` → `Unsaved seed 92`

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
Diff parameters
Run 17 · Read only
Reproduction target
Run 17
Experiment
ridge:v3 · seed 41
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/replicate/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/replicate-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L285)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A designer tweaking a seed wants to send a colleague the parameters that produced the saved image.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#replicate`

Reset before each trial. Keep the steps within a trial together. Open **Run details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Run details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　改变种子，对比快照与草稿，再还原并确认没有差异。

`Change seed to 92` → `Diff parameters` → `Revert to 41`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L164)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Let the output image own its parameter snapshot. Provide a separate path to copy current edits when a seed diverges from the rendered image.

复现参数归属成图，当前改稿另行复制。

Bind each preview to a frozen input snapshot. Offer a copyable invocation for that snapshot and mark subsequent edits as pending.

**Trade-off · 取舍**　A live code block bound only to current controls can misrepresent an earlier result.

**Check in your project · 项目验收**　Change the seed after generation. Copying the previous run still yields its original seed and version.

**Study prompt · 用户验证**　Transfer to saved chart queries with an immutable execution ID. Reproducing the draft instead of run 17 counts as failure.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Perplexity](https://github.com/Billy775326/frontend-md/wiki/Example-perplexity) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-replicate) · [Runway →](https://github.com/Billy775326/frontend-md/wiki/Example-runwayml)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/replicate.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L149) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-replicate)
