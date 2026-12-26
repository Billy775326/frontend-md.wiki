**Cohere · 检索实验对比**

**Compare retrieval experiments**　Check the query set before loading a run. Trace a lead in overall recall to the topic where that run misses more answers. 载入结果前先核对查询集。总分领先时，指出漏答更多的主题，让评测人员逐条核对示例排名。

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
cohere
Evaluation lab
Evaluation setup
Export CSV
Search evaluation
Retrieval benchmarks
Product manuals
Support tickets
Recall at 5
Tickets v2 · 560 queries · One relevant answer per query
Run A
Dense retrieval
83.9%
470 / 560 hits
Run B
Hybrid retrieval
Run B unavailable
No results loaded for this dataset.
Load Run B
Results by topic
Open a topic to inspect a query
Topic	Queries	Run A	Run B
Billing	240	85.8%	—
Sync issues	180	84.4%	—
Account access	140	80%	—
Tickets v2 / Recall at 5
Local sample data
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cohere/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cohere-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/cohere.js#L135)

**Visual reference · 视觉参考**　Mineral cards and deep green bands divide the white editorial field. A research table supplies a denser comparison surface.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　评测负责人能判断两次检索是否用了同一批问题，找到总分掩盖的漏答，并用排名和命中数解释是否适合切换客服索引。

**Same action · 同一步操作**　`Support tickets` → `Run B unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
cohere
Evaluation lab
Evaluation setup
Export CSV
Search evaluation
Retrieval benchmarks
Product manuals
Support tickets
Recall at 5
Tickets v2 · 560 queries · One relevant answer per query
1 of 2 runs loaded
Check coverage
Run A
Dense retrieval
83.9%
470 / 560 hits
Run B
Hybrid retrieval
Run B unavailable
Matching results are available locally.
Load Run B
No paired score
The manuals score cannot be used for support tickets.
Required · Tickets v2 / 560 queries
Results by topic
Open a topic to inspect a query
Topic	Queries	Run A	Run B
Billing	240	85.8%	—
Sync issues	180	84.4%	—
Account access	140	80%	—
Tickets v2 / Recall at 5
Local sample data
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/cohere/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cohere-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L20)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A retrieval lead must decide whether a win on manuals warrants switching the support index.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cohere`

Reset before each trial. Keep the steps within a trial together. Open **Evaluation setup** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Evaluation setup**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　对比手册，切到客服工单核对缺测，再返回手册查看总分领先的方案在哪个主题落后。

`Compare recall` → `Support tickets` → `Product manuals` → `Inspect account access ↓`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L17)

**Separate trial · 重置后另试**

**UX.md**　`Compare recall` → `3 percentage points`　·　Undo / 返回　`Hide difference`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
cohere
Evaluation lab
Evaluation setup
Export CSV
Search evaluation
Retrieval benchmarks
Product manuals
Support tickets
Recall at 5
Manuals v3 · 1,200 queries · One relevant answer per query
Hide difference
Run A
Dense retrieval
91%
1,092 / 1,200 hits
Run B
Hybrid retrieval
88%
1,056 / 1,200 hits
Run A leads by 3 percentage points
On account access queries, Run A finds 18 fewer answers.
Inspect account access ↓
Both hit 989
A only 103
B only 67
Both miss 41
Results by topic
Open a topic to inspect a query
Topic	Queries	Run A	Run B	B − A (hits)
Installation	480	94.2%	85.8%	-40
Troubleshooting	400	90%	86.5%	-14
Account access Run A trails by 18 hits	320	87.5%	93.1%	+18
Manuals v3 / Recall at 5
Local sample data
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Keep the dataset choice above both scores. Expand the query beneath its topic so the ranks and sample size stay together. If the two query sets differ, show coverage and the required snapshot before ranking either run.

数据集决定两列的对照范围。原行下展开示例和排名。查询集不一致时只显示覆盖情况和所需版本。

Keep the dataset switch in the green band. Compare two runs on a shared scale and open a topic to see where the expected answer ranked.

**Trade-off · 取舍**　Cards with independent scales can make small improvements look large.

**Check in your project · 项目验收**　Switch to tickets, reject a mismatched result and load Tickets v2. Verify that Run B leads overall but finds fewer account access answers. Unload it and check that its score disappears from both the page and CSV.

**Study prompt · 用户验证**　Ask a retrieval lead to advise on a support rollout using only the exported numbers and one inspected query. Count cross-dataset claims and missed topic losses. If people mistake one query for the size of a regression, lead with the paired topic counts. No user study or live model evaluation is implied.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Claude](https://github.com/Billy775326/frontend-md/wiki/Example-claude) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-cohere) · [DeepSeek →](https://github.com/Billy775326/frontend-md/wiki/Example-deepseek)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/cohere.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L37) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-cohere)
