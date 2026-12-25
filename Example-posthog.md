**PostHog · 会话回放定位**

**Link a replay to an event**　Bookmark playback before seeking to the error. Offer a return to the captured time without forcing replay from the beginning. 查错前记下当前时间，定位错误后仍可回到刚才的播放点。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　六秒处有个值得回看的动作。先查结账失败原因，再找回最初的位置。

<a name="example-posthog"></a>

**Same action · 同一步操作**　`Inspect error` → `00:42 paused`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png" width="49%" align="top" alt="PostHog · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png" width="49%" align="top" alt="PostHog · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png" width="100%" align="top" alt="PostHog · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png" width="100%" align="top" alt="PostHog · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-posthog)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Session replay**
>
> Locate the checkout error in a recorded visit.

**Base example · 基础示例**　`Inspect error` → `00:42 paused`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Checkout
Return to start
00:42 paused
Validation error · Postal code missing
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/posthog/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/posthog-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L156)

**Visual reference · 视觉参考**　A cream documentation surface and playful marginal illustrations invite exploration.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖色边栏承载事件说明，定位错误后从原时间继续回放。

**Same action · 同一步操作**　`Inspect error` → `00:42 paused`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Checkout
Inspection
00:42
Field
Postal code
Playback
Paused
Return to start
00:42 paused
Validation error · Postal code missing
Bookmark 00:06
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/posthog/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/posthog-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L200)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A researcher needs to inspect a checkout error without moving an earlier bookmark.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#posthog`

Reset before each trial. Keep the steps within a trial together. Open **Recording** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Recording**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　标记六秒处，定位四十二秒的错误，返回后核对标记仍属原时刻。

`Bookmark 00:06` → `Inspect error` → `Return to start`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L117)

**Separate trial · 重置后另试**

**UX.md**　`Bookmark 00:06` → `Saved · 00:06`　·　Undo / 返回　`Clear bookmark`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Checkout
Inspect error
00:06 playing
00:42 · One recorded error
Clear bookmark
Saved · 00:06
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Playback and time · 播放与时间定位](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/playhead.md)　Let an event in the warm side list seek the recording. If that interval is redacted, keep the event available and explain the gap.

事件定位录屏，脱敏区间保留事件并解释缺口。

Keep illustration outside the replay. Link timeline markers to an event list with precise times.

**Trade-off · 取舍**　A separate event browser breaks playback context.

**Check in your project · 项目验收**　Select a recorded error, inspect its properties and resume from the same timestamp.

**Study prompt · 用户验证**　For interview analysis store annotations by media time. Count attempts to find the original moment by scrubbing.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← PlanetScale](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-posthog) · [Prisma →](https://github.com/Billy775326/frontend-md/wiki/Example-prisma)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/posthog.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L437) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-posthog)
