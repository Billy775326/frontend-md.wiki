[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Midjourney · 生成图变体评选

**Compare image variations**

**给参与者的任务**　对比候选图的地平线位置。请说明你如何保证换图时参考画面和观察比例一致。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　An art director must judge a horizon against the same reference crop while switching between two candidates.

**体验目标**　浅色工作区固定参考图并同步缩放，选图时收起高对比品牌装饰。

Both images show the result of **Candidate B**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/midjourney-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/midjourney/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L97)

[![Midjourney · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png)

**Visual reference · 视觉参考**　The indigo ASCII landing treatment gives way to a light workspace that leaves room for image color.

## DESIGN.md + UX.md

Lock both crops to the same magnification so the horizon remains comparable as candidates change. Keep each seed with its image. 同步放大参考图和候选图，再切换候选图，保持取景和倍率一致，种子跟图走。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/midjourney-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/midjourney/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L160)

[![Midjourney · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#midjourney`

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

## Review · 设计评审

Use the quiet workspace for a contact sheet. Pin one reference and synchronize zoom between it and the candidate.

**Trade-off · 取舍**　Carrying the dark splash artwork into the comparison area would bias contrast judgments.

**Check in your project · 项目验收**　Zoom and change the candidate. Verify the same crop, reference and seed labels remain identifiable.

**Study prompt · 用户验证**　In a print proof lock zoom only for equal page sizes. Record any vote made with unequal crops or a forgotten reference.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/midjourney.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L93) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← LangChain](https://github.com/Billy775326/frontend-md/wiki/Example-langchain) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Minimax →](https://github.com/Billy775326/frontend-md/wiki/Example-minimax)
