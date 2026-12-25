**ElevenLabs · 声音试听选型**

**Audition a voice sample**　Use the waveform as the playback ruler. A phrase jump should move one playhead and keep that time across auditions. 波形和时间码共用一个播放位置，切到另一种声音时从同一句开始。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　导演只想比较两位旁白对尾句停顿的处理。怎样确保听到的是同一句？

<a name="example-elevenlabs"></a>

**Same action · 同一步操作**　`June` → `June · 00:08`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design.png" width="49%" align="top" alt="ElevenLabs · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design-ux.png" width="49%" align="top" alt="ElevenLabs · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design.png" width="100%" align="top" alt="ElevenLabs · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design-ux.png" width="100%" align="top" alt="ElevenLabs · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-elevenlabs)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **One script, two voices**
>
> Choose a narrator for the opening scene of a radio drama.

**Base example · 基础示例**　`June` → `June · 00:08`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
“The afternoon light falls across the empty station.”
Rowan
June
June · 00:08
of 00:20 · Simulated playback
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/elevenlabs/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/elevenlabs-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L30)

**Visual reference · 视觉参考**　Soft photographic gradients distinguish voices on an off-white canvas. The waveform card provides a natural playback target.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅色波形卡承载播放和进度，切换音色时沿用同一试读句，避免多段声音重叠。

**Same action · 同一步操作**　`June` → `June · 00:08`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Rowan
June
“The afternoon light falls across the empty station.”
June · playhead
8 / 20
seconds
June · 00:08
/ 00:20 · Simulated
Jump to final phrase
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/elevenlabs/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/elevenlabs-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L56)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A producer is casting two narrators against the same final phrase and needs the voices aligned in time.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#elevenlabs`

Reset before each trial. Keep the steps within a trial together. Open **Voice direction** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Voice direction**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　跳到尾句，交替试听 June 与 Rowan，核对切换前后时间，再回到第八秒。

`Jump to final phrase` → `June` → `Rowan` → `Return to 00:08`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L39)

**Separate trial · 重置后另试**

**UX.md**　`Jump to final phrase` → `00:16`　·　Undo / 返回　`Return to 00:08`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Rowan
June
“The afternoon light falls across the empty station.”
Rowan · 00:16
/ 00:20 · Simulated
Return to 00:08
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Playback and time · 播放与时间定位](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/playhead.md)　Place voice choice beside the waveform so one sentence survives a voice change. Comparing timings across different scripts requires independent playheads.

同句换音色沿用试读文本，不同台词分开定位。

Keep the same sample sentence and timestamp when switching voices. Put play, pause and duration next to the waveform.

**Trade-off · 取舍**　Simultaneous hover playback makes comparison unintelligible and excludes touch.

**Check in your project · 项目验收**　Switch voices midway. Only one sample plays and its place in the sentence is recoverable.

**Study prompt · 用户验证**　For language lessons synchronize translations by phrase if durations differ. Measure unnecessary seeks after switching speaker.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← DeepSeek](https://github.com/Billy775326/frontend-md/wiki/Example-deepseek) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-elevenlabs) · [Gemini →](https://github.com/Billy775326/frontend-md/wiki/Example-gemini)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/elevenlabs.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L53) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

[↑ Compare · 返回对照图](#user-content-example-elevenlabs)
