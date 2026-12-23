[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Runway · 视频片段裁切

**Trim a video shot**

**给参与者的任务**　需要保留原片第四秒到第十秒的画面。交付片段有多长？如果撤回这次剪辑会怎样？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A film editor must check that a six-second loop ends before the next shot.

**体验目标**　暗色画面下方放入出点与时间码，键盘可精调，回放限定在选段内。

Both images show the result of **Trim to selection**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Edit a shot**
>
> Cut a six-second establishing shot from the landscape sequence.

**Base example · 基础示例**　`Trim to selection` → `Clip duration · 6 s`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
00:04 — 00:10
In 00:04
Out 00:10
Clip duration · 6 s
Restore full clip
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/runwayml-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/runwayml/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L196)

[![Runway · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design.png)

**Visual reference · 视觉参考**　Edge-to-edge film imagery dominates a dark stage with restrained editorial controls.

## DESIGN.md + UX.md

Use the space below the frame for a proportional trim track. Preview the selected interval before committing and keep the source recoverable. 画面下方用等比例轨道预览入出点，预览不会裁剪原片，应用后可以恢复。

**Same action · 同一步操作**　`Trim to selection` → `Clip duration · 6 s`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
00:04 — 00:10
Scrub selection
4
s
In 00:04
Out 00:10
Clip duration · 6 s
Restore full clip
Preview range
Timeline · 0–16 s
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/runwayml-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/runwayml/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L300)

[![Runway · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#runwayml`

Reset before each trial. Keep the steps within a trial together. Open **Edit list** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Edit list**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　裁到四至十秒，预览循环，退出后恢复完整片段。

`Trim to selection` → `Preview range` → `Exit range preview` → `Restore full clip`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L173)

**Separate trial · 重置后另试**

**UX.md**　`Preview range` → `Loop · 04–10`　·　Undo / 返回　`Exit range preview`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
00:00 — 00:16
In 00:04
Out 00:10
Source duration · 16 s
Trim to selection
Exit range preview
Loop · 04–10 · Simulated
~~~

</details>

## Review · 设计评审

Place in and out handles directly under the preview. Expose timecode fields for precise keyboard edits and a bounded playback loop.

**Trade-off · 取舍**　Persistent tool cards over the image hide framing near the edges.

**Check in your project · 项目验收**　Set both endpoints by keyboard, replay and verify playback stays inside the marked range.

**Study prompt · 用户验证**　For podcast edits use audio boundaries instead of frame numbers. Ask for the final duration and note end-time answers of ten seconds.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/runwayml.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L157) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

---

[← Replicate](https://github.com/Billy775326/frontend-md/wiki/Example-replicate) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Together AI →](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai)
