[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Suno · 生成歌曲多版本试听

**Compare generated takes**

**给参与者的任务**　把试听从长版本换成短版本。刚才的位置还有效吗？从头听过后能回到哪里？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A songwriter switching takes needs a valid time inside the shorter recording.

**体验目标**　深色试听区按提示词归组，切换短版本时校正进度并停止旧音频。

Both images show the result of **Take B**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Alternate takes**
>
> Compare two versions of the same instrumental passage.

**Base example · 基础示例**　`Take B` → `Clamped to 00:24`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Take A
Take B
Night train · Instrumental
Clamped to 00:24
Take A stopped · Take B ended
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/suno-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/suno/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L139)

[![Suno · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png)

**Visual reference · 视觉参考**　Ivory pills sit on a dark listening surface with expressive cover art.

## DESIGN.md + UX.md

Offer a common zero point for auditioning takes of unequal length. Restore the original listening position only within the current duration. 从同一起点比对两段试听，返回原进度时限制在当前版本时长内。

**Same action · 同一步操作**　`Take B` → `Clamped to 00:24`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Audition from start
Take A
Take B
Night train · Instrumental
Clamped to 00:24
Take A stopped · Take B ended
Take B
24 / 24
seconds
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/suno-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/suno/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L169)

[![Suno · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#suno`

Reset before each trial. Keep the steps within a trial together. Open **Recording notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Recording notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切到短版本，核对播放头截断位置，从头试听，再恢复进度。

`Take B` → `Audition from start` → `Restore playhead`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L102)

**Separate trial · 重置后另试**

**UX.md**　`Audition from start` → `00:00 / 01:00`　·　Undo / 返回　`Restore playhead`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Restore playhead
Take A
Take B
Night train · Instrumental
00:00 / 01:00
~~~

</details>

## Review · 设计评审

Group takes by prompt. Synchronize a single playback position across candidates and keep the chosen take labeled.

**Trade-off · 取舍**　Independent auto-playing cards prevent meaningful listening comparisons.

**Check in your project · 项目验收**　Switch to a shorter take beyond its end. Show the adjusted position and stop the old audio.

**Study prompt · 用户验证**　For video alternates bound each seek to the clip. Ask whether the previous time was valid and listen for overlapping playback in a live player.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/suno.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L941) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Spotify](https://github.com/Billy775326/frontend-md/wiki/Example-spotify) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [The Verge →](https://github.com/Billy775326/frontend-md/wiki/Example-theverge)
