[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# 1win · 实时赛程跟踪

**Follow a live fixture board**

**给参与者的任务**　你在关注二号场地。其他场次比分变动后，如何确定你看的仍是原来的比赛？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A spectator following one pitch needs to stay on that fixture when another score changes.

**体验目标**　深色密集赛程用文字配状态色，比分刷新后固定当前赛事与焦点。

Both images show the result of **Refresh scores**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Live fixtures**
>
> Follow the pinned fixture while checking the other two live scores.

**Base example · 基础示例**　`Refresh scores` → `Orchard 2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Live · 3 fixtures
Replay opening scores
Pitch | Home | Away | Time
01 | Orchard 2 | West 0 | 71′
02 · Pinned | City 2 | Park 2 | 63′
03 | Vale 0 | Union 1 | 12′
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/1win-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/1win/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L1)

[![1win · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png)

**Visual reference · 视觉参考**　Dense near-black rails use heavy type with green and blue signals.

## DESIGN.md + UX.md

Follow one fixture by pitch ID through a score update. Let the reader isolate City and Park without losing the surrounding schedule. 按场次锁定 02 号球场，比分刷新后保留关注对象，退出后恢复全场赛程。

**Same action · 同一步操作**　`Refresh scores` → `Orchard 2`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Score refresh · Match selection follows the pitch number
Follow pitch 02
Live · 3 fixtures
Replay opening scores
Pitch | Home | Away | Time
01 | Orchard 2 | West 0 | 71′
02 · Pinned | City 2 | Park 2 | 63′
03 | Vale 0 | Union 1 | 12′
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/1win-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/1win/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L1)

[![1win · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#1win`

Reset before each trial. Keep the steps within a trial together. Open **Matchday** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Matchday**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　刷新比分，锁定二号场地，重放开场数据，确认关注对象没有跟随名次移动。

`Refresh scores` → `Follow pitch 02` → `Replay scores`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Follow pitch 02` → `Pitch 02 · 63′`　·　Undo / 返回　`All fixtures`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
All fixtures
Pitch 02 · 63′
City 2 – Park 1
Refresh scores
~~~

</details>

## Review · 设计评审

For a read-only score board, anchor the chosen match and pair live indicators with text and update time.

**Trade-off · 取舍**　Automatic rail rotation moves a match away while someone is reading it.

**Check in your project · 项目验收**　Update three scores while one fixture has focus. Its position and focus stay stable.

**Study prompt · 用户验证**　For live tournament boards key selection by fixture. Ask which match changed and which the visitor followed.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/1win.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L837) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

---

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Al Jazeera →](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera)
