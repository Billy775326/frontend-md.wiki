[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Midjourney · 生成图变体评选

**Compare image variations**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/midjourney-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/midjourney/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L128)

[![Midjourney · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png)

**Visual reference · 视觉参考**　The indigo ASCII landing treatment gives way to a light workspace that leaves room for image color.

## DESIGN.md + UX.md

Lock both crops to the same magnification so the horizon remains comparable as candidates change. Keep each seed with its image. 同步放大参考图和候选图，再切换候选图，保持取景和倍率一致，种子跟图走。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/midjourney-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/midjourney/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L199)

[![Midjourney · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#midjourney`

Choose a version and reset before each action. Open **Art direction** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Art direction**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use the quiet workspace for a contact sheet. Pin one reference and synchronize zoom between it and the candidate.

浅色工作区固定参考图并同步缩放，选图时收起高对比品牌装饰。

**Trade-off · 取舍**　Carrying the dark splash artwork into the comparison area would bias contrast judgments.

**Check in your project · 项目验收**　Zoom and change the candidate. Verify the same crop, reference and seed labels remain identifiable.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/midjourney.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L93) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← LangChain](https://github.com/Billy775326/frontend-md/wiki/Example-langchain) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Minimax →](https://github.com/Billy775326/frontend-md/wiki/Example-minimax)
