**BMW M · 赛道圈速分析**

**Explore a circuit lap**　Scrub between sectors using the numbered controls. Put elapsed time beside the selected interval so a driver need not subtract timestamps. 在赛段时间轴上同时核对单段用时和起止时间，换段后更新定位。

[Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　查看第四圈的第二段。该段实际用了多长时间，为什么和结束时刻不同？

<a name="example-bmw-m"></a>

**Same action · 同一步操作**　`Sector 2` → `00:34 — 01:02`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design.png" width="49%" align="top" alt="BMW M · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png" width="49%" align="top" alt="BMW M · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design.png" width="100%" align="top" alt="BMW M · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png" width="100%" align="top" alt="BMW M · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-bmw-m)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Circuit analysis**
>
> Compare the opening sectors of a recorded lap.

**Base example · 基础示例**　`Sector 2` → `00:34 — 01:02`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sector 2
Sector 1
Sector 2
00:34 — 01:02
Lap 04 · Recorded session
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/bmw-m/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-m-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L14)

**Visual reference · 视觉参考**　White uppercase type over dark motorsport photography highlights event identity.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色赛道图与分段时间联动，选择区段同步定位视频。

**Same action · 同一步操作**　`Sector 2` → `00:34 — 01:02`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sector 2
Sector 1
Sector 2
00:34 — 01:02
Lap 04 · Recorded session
Show splits
Lap 04
Sector 2 · lap second
34
s
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bmw-m/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-m-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L15)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A circuit analyst wants the second sector duration without confusing elapsed lap time with split time.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bmw-m`

Reset before each trial. Keep the steps within a trial together. Open **Session** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Session**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　定位第二段，显示分段计时，切回第一段核对边界。

`Sector 2` → `Show splits` → `Sector 1`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/automotive.js#L11)

**Separate trial · 重置后另试**

**UX.md**　`Show splits` → `34 seconds`　·　Undo / 返回　`Hide splits`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sector 1
Sector 1
Sector 2
00:00 — 00:34
Lap 04 · Recorded session
Hide splits
Lap 04
Sector 1 · Current
34 seconds
Sector 2
28 seconds
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Playback and time · 播放与时间定位](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/playhead.md)　Let a sector on the dark track seek the replay. Without a matching lap timestamp, leave timing readable and disable that jump.

赛段联动同圈视频，时间戳缺失时仅展示计时。

Keep a track outline beside split times. Selecting a sector seeks the recording and marks the corresponding segment.

**Trade-off · 取舍**　A looping highlight reel hides exact sector boundaries.

**Check in your project · 项目验收**　Select sector two by keyboard and verify the timeline, track and split label agree.

**Study prompt · 用户验证**　For workout intervals distinguish clock position from segment duration. Ask for the duration of sector two in seconds.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← BMW](https://github.com/Billy775326/frontend-md/wiki/Example-bmw) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#user-content-example-bmw-m) · [Bugatti →](https://github.com/Billy775326/frontend-md/wiki/Example-bugatti)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/bmw-m.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1021) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

[↑ Compare · 返回对照图](#user-content-example-bmw-m)
