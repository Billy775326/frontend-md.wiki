**Midjourney · 生成图变体评选**

**Compare image variations**　Lock both crops to the same magnification so the horizon remains comparable as candidates change. Keep each seed with its image. 同步放大参考图和候选图，再切换候选图，保持取景和倍率一致，种子跟图走。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　对比候选图的地平线位置。请说明你如何保证换图时参考画面和观察比例一致。

<a name="example-midjourney"></a>

**Same action · 同一步操作**　`Candidate B` → `Seed 78`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png" width="49%" align="top" alt="Midjourney · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png" width="49%" align="top" alt="Midjourney · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png" width="100%" align="top" alt="Midjourney · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png" width="100%" align="top" alt="Midjourney · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-midjourney)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Variation study**
>
> Pick a color treatment for the mountain print series.

**Base example · 基础示例**　`Candidate B` → `Seed 78`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Candidate A
Candidate B
Reference
Seed 07 · Crop 1:1
Dusk
Seed 78 · Crop 1:1
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/midjourney/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/midjourney-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L97)

**Visual reference · 视觉参考**　The indigo ASCII landing treatment gives way to a light workspace that leaves room for image color.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅色工作区固定参考图并同步缩放，选图时收起高对比品牌装饰。

**Same action · 同一步操作**　`Candidate B` → `Seed 78`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Zoom pair
Both crops · Fit
Linked centers · Horizon study
Candidate A
Candidate B
Reference
Seed 07 · Crop 1:1
Dusk
Seed 78 · Crop 1:1
Proof framing
Square
Wide delivery
1:1 · Keep both edges
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/midjourney/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/midjourney-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L160)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An art director must judge a horizon against the same reference crop while switching between two candidates.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#midjourney`

Reset before each trial. Keep the steps within a trial together. Open **Art direction** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Art direction**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　放大成对画面，换到候选 B，再缩回全图，核对参考图与两侧种子。

`Zoom pair` → `Candidate B` → `Fit pair`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L84)

**Separate trial · 重置后另试**

**UX.md**　`Zoom pair` → `Both crops · 170%`　·　Undo / 返回　`Fit pair`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Fit pair
Both crops · 170%
Linked centers · Horizon study
Candidate A
Candidate B
Reference
Seed 07 · Crop 1:1
Morning
Seed 25 · Crop 1:1
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Canvas tools · 画布工具](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/canvas.md)　Pin the reference outside the candidate grid and couple zoom only for comparable crops. Free the two views when aspect ratios hide different regions.

同构图联动缩放。裁切范围不同，允许分别检查边缘。

Use the quiet workspace for a contact sheet. Pin one reference and synchronize zoom between it and the candidate.

**Trade-off · 取舍**　Carrying the dark splash artwork into the comparison area would bias contrast judgments.

**Check in your project · 项目验收**　Zoom and change the candidate. Verify the same crop, reference and seed labels remain identifiable.

**Reference and proposed test · 参考依据与验证提案**　[Midjourney inspiration images](https://docs.midjourney.com/hc/en-us/articles/32040250122381-Inspiration-Images)　An inspiration image can influence generation. Pair inspection is a separate proposal. Place a flaw near the edge of a portrait and compare it with a landscape crop. Record whether the reviewer can find the flaw without losing the reference.

参考图可影响生成。把瑕疵放在竖图边缘，与横图对比，观察审阅人能否保留参考图并找到瑕疵。

**Study prompt · 用户验证**　In a print proof lock zoom only for equal page sizes. Record any vote made with unequal crops or a forgotten reference.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← LangChain](https://github.com/Billy775326/frontend-md/wiki/Example-langchain) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-midjourney) · [Minimax →](https://github.com/Billy775326/frontend-md/wiki/Example-minimax)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/midjourney.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L93) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-midjourney)
