[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# PostHog · 会话回放定位

**Link a replay to an event**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/posthog-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/posthog/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L156)

[![PostHog · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design.png)

**Visual reference · 视觉参考**　A cream documentation surface and playful marginal illustrations invite exploration.

## DESIGN.md + UX.md

Bookmark playback before seeking to the error. Offer a return to the captured time without forcing replay from the beginning. 查错前记下当前时间，定位错误后仍可回到刚才的播放点。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/posthog-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/posthog/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L200)

[![PostHog · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#posthog`

Choose a version and reset before each action. Open **Recording** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Recording**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep illustration outside the replay. Link timeline markers to an event list with precise times.

暖色边栏承载事件说明，定位错误后从原时间继续回放。

**Trade-off · 取舍**　A separate event browser breaks playback context.

**Check in your project · 项目验收**　Select a recorded error, inspect its properties and resume from the same timestamp.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/posthog.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L437) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← PlanetScale](https://github.com/Billy775326/frontend-md/wiki/Example-planetscale) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Prisma →](https://github.com/Billy775326/frontend-md/wiki/Example-prisma)
