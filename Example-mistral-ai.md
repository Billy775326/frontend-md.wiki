**Mistral AI · 模型部署路径选择**

**Choose a model deployment path**　Keep the choice of hosting upstream of the checklist. Replace region and access checks with hardware checks as soon as the path changes. 日落色条下先选托管方式，再按路径切换清单，避免沿用另一种部署的准备条件。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　如果把服务迁回自己的机房，团队要多负责哪些准备工作？交给托管平台后还有哪些选择？

<a name="example-mistral-ai"></a>

**Same action · 同一步操作**　`Self-managed` → `Local prerequisites`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design.png" width="49%" align="top" alt="Mistral AI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design-ux.png" width="49%" align="top" alt="Mistral AI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design.png" width="100%" align="top" alt="Mistral AI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design-ux.png" width="100%" align="top" alt="Mistral AI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mistral-ai)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Choose your deployment**
>
> Choose where the team will run its first language model.

**Base example · 基础示例**　`Self-managed` → `Local prerequisites`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hosted
Self-managed
Local prerequisites
Check memory, disk space and supported hardware.
Example model · 16 GB RAM · 8 GB free
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mistral.ai/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mistral.ai-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L121)

**Visual reference · 视觉参考**　Landscape photography and a sunset stripe establish an expressive introduction over warm, light reading surfaces.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　日落色负责引入，浅色区说明托管和自部署前提，切换路径时更新准备清单。

**Same action · 同一步操作**　`Self-managed` → `Local prerequisites`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hosted
Self-managed
Local prerequisites
Check memory, disk space and supported hardware.
Example model · 16 GB RAM · 8 GB free
Review requirements
Local readiness
16 GB RAM available
8 GB disk available
Hardware supported
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/mistral.ai/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mistral.ai-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L198)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An infrastructure buyer needs to identify who provisions hardware before choosing a hosting path.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mistral.ai`

Reset before each trial. Keep the steps within a trial together. Open **Project needs** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project needs**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切换自托管，核对内存和磁盘，再选托管，确认清单改为区域要求。

`Self-managed` → `Review requirements` → `Hosted`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L108)

**Separate trial · 重置后另试**

**UX.md**　`Review requirements` → `Select region`　·　Undo / 返回　`Close checklist`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hosted
Self-managed
Hosted access
Choose a workspace and prepare an API credential.
Managed endpoint · Region selected at setup
Close checklist
1 · Select region
2 · Workspace
3 · API credential
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Switching views · 同级视图切换](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/tabs.md)　Switch the checklist directly below the hosting choice on the pale surface. When setup creates infrastructure, split provisioning into a confirmed step.

切换托管方式只换清单，实际开通资源单独确认。

Use the warm section for a choice between hosted access and self-managed deployment. Reveal the relevant prerequisites and one next step.

**Trade-off · 取舍**　Two equally prominent hero buttons leave operational requirements unexplained.

**Check in your project · 项目验收**　Switch from hosted to self-managed. Hosted credentials disappear and local resource requirements precede setup.

**Study prompt · 用户验证**　Apply the split to managed databases only when responsibility moves. Ask who supplies storage on each path.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Minimax](https://github.com/Billy775326/frontend-md/wiki/Example-minimax) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-mistral-ai) · [Ollama →](https://github.com/Billy775326/frontend-md/wiki/Example-ollama)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/mistral.ai.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L109) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-mistral-ai)
