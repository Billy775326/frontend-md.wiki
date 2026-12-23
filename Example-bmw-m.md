[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# BMW M · 赛道圈速分析

**Explore a circuit lap**

**给参与者的任务**　查看第四圈的第二段。该段实际用了多长时间，为什么和结束时刻不同？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A circuit analyst wants the second sector duration without confusing elapsed lap time with split time.

**体验目标**　深色赛道图与分段时间联动，选择区段同步定位视频。

Both images show the result of **Sector 2**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-m-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/bmw-m/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L14)

[![BMW M · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design.png)

**Visual reference · 视觉参考**　White uppercase type over dark motorsport photography highlights event identity.

## DESIGN.md + UX.md

Scrub between sectors using the numbered controls. Put elapsed time beside the selected interval so a driver need not subtract timestamps. 在赛段时间轴上同时核对单段用时和起止时间，换段后更新定位。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-m-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bmw-m/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L15)

[![BMW M · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bmw-m`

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

## Review · 设计评审

Keep a track outline beside split times. Selecting a sector seeks the recording and marks the corresponding segment.

**Trade-off · 取舍**　A looping highlight reel hides exact sector boundaries.

**Check in your project · 项目验收**　Select sector two by keyboard and verify the timeline, track and split label agree.

**Study prompt · 用户验证**　For workout intervals distinguish clock position from segment duration. Ask for the duration of sector two in seconds.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/bmw-m.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1021) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← BMW](https://github.com/Billy775326/frontend-md/wiki/Example-bmw) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [Bugatti →](https://github.com/Billy775326/frontend-md/wiki/Example-bugatti)
