**Suno · 生成歌曲多版本试听**

**Compare generated takes**　Offer a common zero point for auditioning takes of unequal length. Restore the original listening position only within the current duration. 从同一起点比对两段试听，返回原进度时限制在当前版本时长内。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　把试听从长版本换成短版本。刚才的位置还有效吗？从头听过后能回到哪里？

<a name="example-suno"></a>

**Same action · 同一步操作**　`Take B` → `Clamped to 00:24`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png" width="49%" align="top" alt="Suno · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png" width="49%" align="top" alt="Suno · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png" width="100%" align="top" alt="Suno · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png" width="100%" align="top" alt="Suno · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-suno)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/suno/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/suno-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L139)

**Visual reference · 视觉参考**　Ivory pills sit on a dark listening surface with expressive cover art.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色试听区按提示词归组，切换短版本时校正进度并停止旧音频。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/suno/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/suno-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L169)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A songwriter switching takes needs a valid time inside the shorter recording.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#suno`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Playback and time · 播放与时间定位](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/playhead.md)　Group audition controls by prompt and stop the prior take. If a shorter variant ends before the current offset, show the new start explicitly.

按提示词分组试听，短版本超出时长需明确新起点。

Group takes by prompt. Synchronize a single playback position across candidates and keep the chosen take labeled.

**Trade-off · 取舍**　Independent auto-playing cards prevent meaningful listening comparisons.

**Check in your project · 项目验收**　Switch to a shorter take beyond its end. Show the adjusted position and stop the old audio.

**Study prompt · 用户验证**　For video alternates bound each seek to the clip. Ask whether the previous time was valid and listen for overlapping playback in a live player.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Spotify](https://github.com/Billy775326/frontend-md/wiki/Example-spotify) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-suno) · [The Verge →](https://github.com/Billy775326/frontend-md/wiki/Example-theverge)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/suno.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L941) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

[↑ Compare · 返回对照图](#user-content-example-suno)
