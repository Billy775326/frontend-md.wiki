[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# 1win · 实时赛程跟踪

**Follow a live fixture board**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/1win-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/1win/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L1)

[![1win · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#1win`

Choose a version and reset before each action. Open **Matchday** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Matchday**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

For a read-only score board, anchor the chosen match and pair live indicators with text and update time.

深色密集赛程用文字配状态色，比分刷新后固定当前赛事与焦点。

**Trade-off · 取舍**　Automatic rail rotation moves a match away while someone is reading it.

**Check in your project · 项目验收**　Update three scores while one fixture has focus. Its position and focus stay stable.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/1win.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L837) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

---

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Al Jazeera →](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera)
