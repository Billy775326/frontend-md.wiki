[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Minimax · 多模态模型选型

**Choose a generation modality**

**给参与者的任务**　需要一段不能剪接的十二秒镜头。哪种模型可以交付，剩下的余量是多少？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A producer needs an uninterrupted twelve-second shot and cannot hide a shortfall with a cut.

**体验目标**　渐变卡区分输出类型，进入同类后按时长和格式对齐比较，解释不兼容项。

Both images show the result of **Require 12 seconds**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Choose a video model**
>
> Find a model that can render a continuous product shot.

**Base example · 基础示例**　`Require 12 seconds` → `Limit exceeded`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Video
Clear duration
Motion XL
15 s maximum · MP4
Available
Motion S
8 s maximum · MP4Limit exceeded · Needs 12 s
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/minimax-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/minimax/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L107)

[![Minimax · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design.png)

**Visual reference · 视觉参考**　Colored gradient cards differentiate model families. A white comparison matrix can hold exact capability values.

## DESIGN.md + UX.md

Translate the shot duration into remaining capacity for each model. Expose the exact shortfall so a creator can change the model or shorten the take. 把镜头时长换算成可用余量，明确哪一款需要缩短几秒，保留不兼容项供比较。

**Same action · 同一步操作**　`Require 12 seconds` → `Limit exceeded`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Required
12 seconds
Edit allowance
One take only
Check 12 s shot
Continuous MP4 · One take
Video
Clear duration
Motion XL
15 s maximum · MP4
Available
Motion S
8 s maximum · MP4Limit exceeded · Needs 12 s
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/minimax-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/minimax/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L178)

[![Minimax · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#minimax`

Reset before each trial. Keep the steps within a trial together. Open **Shot brief** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Shot brief**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　设定十二秒连续镜头，核对两种模型的余量，清除限定后说明谁仍然不够。

`Require 12 seconds` → `Check 12 s shot` → `Hide shot check` → `Clear duration`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L99)

**Separate trial · 重置后另试**

**UX.md**　`Check 12 s shot` → `4 s short`　·　Undo / 返回　`Hide shot check`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide shot check
Continuous MP4 · One take
Model | Margin for this shot
Motion XL | 3 s spare
Motion S | 4 s short
Video
Require 12 seconds
Motion XL
15 s maximum · MP4
Available
Motion S
8 s maximum · MP4
Available
~~~

</details>

## Review · 设计评审

Start with output type, then align duration, input limits and supported formats for eligible models. Carry the selection into a trial.

**Trade-off · 取舍**　A carousel makes people memorize limits across slides.

**Check in your project · 项目验收**　Choose video, then require a duration only one option supports. Explain each exclusion and preserve the chosen output type.

**Study prompt · 用户验证**　For an audio render distinguish one-take limits from a stitched total. Ask which model can deliver without an edit.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/minimax.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L101) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Midjourney](https://github.com/Billy775326/frontend-md/wiki/Example-midjourney) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Mistral AI →](https://github.com/Billy775326/frontend-md/wiki/Example-mistral-ai)
