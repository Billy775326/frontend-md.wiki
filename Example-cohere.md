**Cohere · 检索实验对比**

**Compare retrieval experiments**　Compute a difference only across matched evaluation sets. On a dataset switch, retire the previous delta as soon as one run is missing. 仅在同一评测集上计算召回率差值。切到工单集时取消差值，缺测不能算零分。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　团队想用手册检索的获胜方案处理客服工单。根据现有实验，你会怎么建议？

<a name="example-cohere"></a>

**Same action · 同一步操作**　`Support tickets` → `Run B unavailable`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design.png" width="49%" align="top" alt="Cohere · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design-ux.png" width="49%" align="top" alt="Cohere · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design.png" width="100%" align="top" alt="Cohere · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design-ux.png" width="100%" align="top" alt="Cohere · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-cohere)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Retrieval benchmarks**
>
> Compare two ranking experiments on the same collection of documents.

**Base example · 基础示例**　`Support tickets` → `Run B unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Product manuals
Support tickets
Experiment | Recall @ 5 | Queries
Run A | 84% | 560
Run B | — | —
Run B unavailable · No matching evaluation on this dataset.
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cohere/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cohere-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L3)

**Visual reference · 视觉参考**　Mineral cards and deep green bands divide the white editorial field. A research table supplies a denser comparison surface.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深绿分区标明数据集，表格按同一尺度对齐分数，切换数据集后清除失效对比。

**Same action · 同一步操作**　`Support tickets` → `Run B unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Product manuals
Support tickets
Experiment | Recall @ 5 | Queries
Run A | 84% | 560
Run B | — | —
Paired runs on support tickets
1 / 2
Run B has no evaluation
Run B unavailable · No matching evaluation on this dataset.
Compare recall
Recall @ 5 · A minus B
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/cohere/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cohere-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L20)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A retrieval lead must decide whether a win on manuals warrants switching the support index.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cohere`

Reset before each trial. Keep the steps within a trial together. Open **Evaluation setup** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Evaluation setup**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　比较手册召回率，切到工单，解释为什么没有赢家，再切回核对分差。

`Compare recall` → `Support tickets` → `Product manuals`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L17)

**Separate trial · 重置后另试**

**UX.md**　`Compare recall` → `3 percentage points`　·　Undo / 返回　`Hide difference`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Product manuals
Support tickets
Experiment | Recall @ 5 | Queries
Run A | 91% | 1200
Run B | 88% | 1200
Same corpus · Same evaluation window
Hide difference
Run A leads by 3 percentage points · 1,200 queries
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Let the green dataset heading own the metric selector. If query populations differ, replace the winner with coverage counts before the reader can switch indexes.

指标归属数据集。样本不齐时先看覆盖量，取消排名。

Use one band to identify the dataset, then align model scores underneath. Select two runs to inspect mismatched results.

**Trade-off · 取舍**　Cards with independent scales can make small improvements look large.

**Check in your project · 项目验收**　Change the dataset while comparing two runs. Incompatible scores disappear and the new dataset is named.

**Study prompt · 用户验证**　For clinical benchmarks match cohorts before showing a rank. Count how often an absent score gets read as zero.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Claude](https://github.com/Billy775326/frontend-md/wiki/Example-claude) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-cohere) · [DeepSeek →](https://github.com/Billy775326/frontend-md/wiki/Example-deepseek)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/cohere.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L37) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-cohere)
