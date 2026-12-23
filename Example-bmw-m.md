[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# BMW M · 赛道圈速分析

**Explore a circuit lap**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-m-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bmw-m/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L15)

[![BMW M · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bmw-m`

Choose a version and reset before each action. Open **Session** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Session**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep a track outline beside split times. Selecting a sector seeks the recording and marks the corresponding segment.

深色赛道图与分段时间联动，选择区段同步定位视频。

**Trade-off · 取舍**　A looping highlight reel hides exact sector boundaries.

**Check in your project · 项目验收**　Select sector two by keyboard and verify the timeline, track and split label agree.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/bmw-m.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1021) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← BMW](https://github.com/Billy775326/frontend-md/wiki/Example-bmw) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [Bugatti →](https://github.com/Billy775326/frontend-md/wiki/Example-bugatti)
