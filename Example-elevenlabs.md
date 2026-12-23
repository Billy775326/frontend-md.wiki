[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# ElevenLabs · 声音试听选型

**Audition a voice sample**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/elevenlabs-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/elevenlabs/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L61)

[![ElevenLabs · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design.png)

**Visual reference · 视觉参考**　Soft photographic gradients distinguish voices on an off-white canvas. The waveform card provides a natural playback target.

## DESIGN.md + UX.md

Use the waveform as the playback ruler. A phrase jump should move one playhead and keep that time across auditions. 波形和时间码共用一个播放位置，切到另一种声音时从同一句开始。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/elevenlabs-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/elevenlabs/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L95)

[![ElevenLabs · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#elevenlabs`

Choose a version and reset before each action. Open **Voice direction** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Voice direction**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the same sample sentence and timestamp when switching voices. Put play, pause and duration next to the waveform.

浅色波形卡承载播放和进度，切换音色时沿用同一试读句，避免多段声音重叠。

**Trade-off · 取舍**　Simultaneous hover playback makes comparison unintelligible and excludes touch.

**Check in your project · 项目验收**　Switch voices midway. Only one sample plays and its place in the sentence is recoverable.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/elevenlabs.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L53) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← DeepSeek](https://github.com/Billy775326/frontend-md/wiki/Example-deepseek) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Gemini →](https://github.com/Billy775326/frontend-md/wiki/Example-gemini)
