**SpaceX · 任务时间线跟踪**

**Track a mission timeline**　Attach a time conversion to the mission clock independently of video. Propagate schedule changes to both zones together. 在暂停视频时也能查看北京时间，延期后两地时钟同步更新。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　发射推迟后，北京的提醒应调到几点？保持视频暂停也能找到答案吗？

<a name="example-spacex"></a>

**Same action · 同一步操作**　`Delay 30 min` → `14:30 UTC`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png" width="49%" align="top" alt="SpaceX · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png" width="49%" align="top" alt="SpaceX · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png" width="100%" align="top" alt="SpaceX · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png" width="100%" align="top" alt="SpaceX · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-spacex)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Mission 08**
>
> Follow a scheduled launch and check the revised time after a delay.

**Base example · 基础示例**　`Delay 30 min` → `14:30 UTC`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Polar orbit
Video paused
June 14
14:30 UTC · Delayed
View original time
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/spacex/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spacex-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L116)

**Visual reference · 视觉参考**　White uppercase headings and full-bleed imagery stand out against black.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　黑色影像下保留独立时间线，暂停视频后仍可查看延期状态和时区。

**Same action · 同一步操作**　`Delay 30 min` → `14:30 UTC`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
14:00 UTC
+30 min
14:30 UTC
Polar orbit
Video paused
June 14
14:30 UTC · Delayed
View original time
Add Beijing time
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spacex/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spacex-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L140)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A viewer following a delayed launch needs to update a local reminder without resuming video.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#spacex`

Reset before each trial. Keep the steps within a trial together. Open **Flight plan** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Flight plan**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　显示北京时间，模拟延后半小时，再查看原时间并核对两个时区。

`Add Beijing time` → `Delay 30 min` → `View original time`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L85)

**Separate trial · 重置后另试**

**UX.md**　`Add Beijing time` → `22:00`　·　Undo / 返回　`UTC only`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Polar orbit
Video paused
June 14
14:00 UTC · Scheduled
Delay 30 min
UTC only
June 14 · 22:00 Beijing · UTC+08
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Live updates · 实时变化](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/live.md)　Keep mission status and zone in a timeline independent of playback. A replay needs its recorded date alongside any live launch changes.

任务时间线独立于视频，回放时间与实时变更分开。

Give the current milestone a text timeline below the media. Pair countdowns with an absolute time and zone.

**Trade-off · 取舍**　A video-only status page hides changes when playback is unavailable.

**Check in your project · 项目验收**　Pause media and delay the scheduled event. The new time and status remain readable.

**Study prompt · 用户验证**　For a broadcast schedule tie reminders to one instant. Ask for the revised local time and verify the player stayed paused.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← PlayStation](https://github.com/Billy775326/frontend-md/wiki/Example-playstation) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-spacex) · [Spotify →](https://github.com/Billy775326/frontend-md/wiki/Example-spotify)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/spacex.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L925) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-spacex)
