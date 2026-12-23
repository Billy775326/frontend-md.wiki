[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# Ferrari · 赛事历史浏览

**Browse racing heritage**

**给参与者的任务**　不播放影片，找出 1984 年蒙扎的档案，再对比前一年同场地的记录。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A racing historian wants to read the correct Monza record with video turned off.

**体验目标**　深色影像与浅色史料交替，按赛季定位，无需播放也能读到赛事记录。

Both images show the result of **1984 season**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Racing archive**
>
> Explore two consecutive seasons in the racing archive.

**Base example · 基础示例**　`1984 season` → `Monza · 1984`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Heritage
1983 season
1984 season
Video paused
Monza · 1984
Archive 84 · Chassis notes and pit log
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ferrari-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ferrari/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L36)

[![Ferrari · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-design.png)

**Visual reference · 视觉参考**　Cinematic dark sequences alternate with bright editorial passages.

## DESIGN.md + UX.md

Let readers replace film with a chronological text index. Follow the selected season without starting playback. 可直接切到赛季文字索引，换年份时标出当季记录，全程不自动播放。

**Same action · 同一步操作**　`1984 season` → `Monza · 1984`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Season
1984
Circuit
Monza
Heritage
1983 season
1984 season
Video paused
Monza · 1984
Archive 84 · Chassis notes and pit log
Text archive
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ferrari-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/ferrari/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L50)

[![Ferrari · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ferrari`

Reset before each trial. Keep the steps within a trial together. Open **Archive notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Archive notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　打开文字档案，查 1984 年蒙扎记录，返回 1983 年再切回影像。

`Text archive` → `1984 season` → `1983 season` → `Show film still`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/automotive.js#L28)

**Separate trial · 重置后另试**

**UX.md**　`Text archive` → `Season index`　·　Undo / 返回　`Show film still`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Show film still
Season index
1983 season
1984 season
Circuit | Record
Monza · 1983 | Starting grid and team notes
Monza · 1984 | Chassis notes and pit log
~~~

</details>

## Review · 设计评审

Use a season index to enter a story. Keep race dates and linked vehicle notes beside each chapter.

**Trade-off · 取舍**　A continuous video timeline prevents direct access to a particular season.

**Check in your project · 项目验收**　Jump to an earlier season with media paused and locate its race notes without playback.

**Study prompt · 用户验证**　For a performance archive pair venue with year. Ask for the season and record without playing media.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/ferrari.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1037) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Bugatti](https://github.com/Billy775326/frontend-md/wiki/Example-bugatti) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [Lamborghini →](https://github.com/Billy775326/frontend-md/wiki/Example-lamborghini)
