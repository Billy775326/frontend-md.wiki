[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Media & Consumer Tech · 媒体与消费科技

<a name="examples"></a>

[1win](#user-content-example-1win) · [Al Jazeera](#user-content-example-aljazeera) · [Apple](#user-content-example-apple) · [DJI](#user-content-example-dji) · [Ghost](#user-content-example-ghost) · [HP](#user-content-example-hp) · [IBM](#user-content-example-ibm) · [NVIDIA](#user-content-example-nvidia) · [Oura](#user-content-example-oura) · [Pinterest](#user-content-example-pinterest) · [PlayStation](#user-content-example-playstation) · [SpaceX](#user-content-example-spacex) · [Spotify](#user-content-example-spotify) · [Suno](#user-content-example-suno) · [The Verge](#user-content-example-theverge) · [Threads](#user-content-example-threads) · [Uber](#user-content-example-uber) · [Vodafone](#user-content-example-vodafone) · [WIRED](#user-content-example-wired)

<details>
<summary>All 19 walkthroughs · 按任务打开完整案例（19）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [1win](https://github.com/Billy775326/frontend-md/wiki/Example-1win) | Follow a live fixture board · 实时赛程跟踪 |
| [Al Jazeera](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera) | Follow a developing story · 突发事件跟进 |
| [Apple](https://github.com/Billy775326/frontend-md/wiki/Example-apple) | Compare product configurations · 产品配置选择 |
| [DJI](https://github.com/Billy775326/frontend-md/wiki/Example-dji) | Match a camera to a shot · 摄影设备选型 |
| [Ghost](https://github.com/Billy775326/frontend-md/wiki/Example-ghost) | Review a newsletter draft · 邮件简报审稿 |
| [HP](https://github.com/Billy775326/frontend-md/wiki/Example-hp) | Find support for a device · 设备支持查询 |
| [IBM](https://github.com/Billy775326/frontend-md/wiki/Example-ibm) | Compare monitoring runs · 跨行比较监测批次 |
| [NVIDIA](https://github.com/Billy775326/frontend-md/wiki/Example-nvidia) | Compare benchmark results · 性能基准对比 |
| [Oura](https://github.com/Billy775326/frontend-md/wiki/Example-oura) | Review a daily trend · 每日趋势回顾 |
| [Pinterest](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest) | Collect visual references · 灵感素材收藏 |
| [PlayStation](https://github.com/Billy775326/frontend-md/wiki/Example-playstation) | Check game edition contents · 游戏版本内容核对 |
| [SpaceX](https://github.com/Billy775326/frontend-md/wiki/Example-spacex) | Track a mission timeline · 任务时间线跟踪 |
| [Spotify](https://github.com/Billy775326/frontend-md/wiki/Example-spotify) | Reorder a playback queue · 播放队列排序 |
| [Suno](https://github.com/Billy775326/frontend-md/wiki/Example-suno) | Compare generated takes · 生成歌曲多版本试听 |
| [The Verge](https://github.com/Billy775326/frontend-md/wiki/Example-theverge) | Scan a technology news feed · 科技资讯速览 |
| [Threads](https://github.com/Billy775326/frontend-md/wiki/Example-threads) | Read a reply chain · 社交回复链阅读 |
| [Uber](https://github.com/Billy775326/frontend-md/wiki/Example-uber) | Confirm a pickup point · 上车点确认 |
| [Vodafone](https://github.com/Billy775326/frontend-md/wiki/Example-vodafone) | Check mobile plan allowances · 通信套餐余量核对 |
| [WIRED](https://github.com/Billy775326/frontend-md/wiki/Example-wired) | Read a long feature · 长篇专题阅读 |

</details>

Keep the reader, viewer or shopper oriented when content changes. Preserve the current item, place or playback time.

更新内容时保留正在看的条目、阅读位置或播放时间，按媒介选择控制方式。

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-1win"></a>

## 1win · 实时赛程跟踪

**Follow a live fixture board**　·　`Refresh scores` → `Orchard 2`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png" width="49%" align="top" alt="1win · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png" width="49%" align="top" alt="1win · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png" width="100%" align="top" alt="1win · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png" width="100%" align="top" alt="1win · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-1win)

</details>

Follow one fixture by pitch ID through a score update. Let the reader isolate City and Park without losing the surrounding schedule. 按场次锁定 02 号球场，比分刷新后保留关注对象，退出后恢复全场赛程。

<details>
<summary>Try both pages · 试一试　Refresh scores</summary>

A spectator following one pitch needs to stay on that fixture when another score changes.

深色密集赛程用文字配状态色，比分刷新后固定当前赛事与焦点。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Matchday**，按 Esc 返回，核对操作结果是否保留。

刷新比分，锁定二号场地，重放开场数据，确认关注对象没有跟随名次移动。

`Refresh scores` → `Follow pitch 02` → `Replay scores`

**UX.md**　`Follow pitch 02` → `Pitch 02 · 63′`　·　Undo / 返回　`All fixtures`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L1)

[10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-1win) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/1win/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-aljazeera"></a>

## Al Jazeera · 突发事件跟进

**Follow a developing story**　·　`Show 3 updates` → `10:45`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design.png" width="49%" align="top" alt="Al Jazeera · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design-ux.png" width="49%" align="top" alt="Al Jazeera · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design.png" width="100%" align="top" alt="Al Jazeera · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design-ux.png" width="100%" align="top" alt="Al Jazeera · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-aljazeera)

</details>

Let a reader mark the current bulletin before loading updates. Keep the earlier headline directly reachable as newer entries arrive. 先记住 10:30 的报道，再加载积压消息，仍可在原文旁找到阅读标记。

<details>
<summary>Try both pages · 试一试　Show 3 updates</summary>

A commuter reading an earlier dispatch wants to see what happened next without losing the update they were reading.

橙色栏目条标出直播更新，阅读旧消息时先提示条数，主动加载后再插入。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Background**，按 Esc 返回，核对操作结果是否保留。

标记十点半消息，载入三条更新，找回标记并收起新增内容。

`Mark 10:30` → `Show 3 updates` → `Hide new entries`

**UX.md**　`Mark 10:30` → `Marked · 10:30`　·　Undo / 返回　`Remove marker`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L16)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L18)

[10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/aljazeera/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-apple"></a>

## Apple · 产品配置选择

**Compare product configurations**　·　`512 GB` → `512 GB selected`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png" width="49%" align="top" alt="Apple · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png" width="49%" align="top" alt="Apple · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png" width="100%" align="top" alt="Apple · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png" width="100%" align="top" alt="Apple · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-apple)

</details>

Compare storage without repeating shared finishes and screen specifications. Keep the chosen capacity next to its relative size. 仅对比存储容量，屏幕和银色外观合并为共同项，选择变化时更新高亮。

<details>
<summary>Try both pages · 试一试　512 GB</summary>

Choose 512 GB, inspect the finish, open the review and return to the gallery. Verify the storage and finish together.

看外观、比容量、复核选择是同一段体验。切换角度和返回展台不会改变选择，复核也不会创建订单。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Specifications**，按 Esc 返回，核对操作结果是否保留。

选 512 GB，查看两档的差异，切到背面后复核配置。返回时验证机身角度、银色和容量都保留。

**UX.md**　`Compare storage` → `Twice the space`　·　Undo / 返回　`Close storage comparison`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/apple.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/apple.js#L1)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-apple) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/apple/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-dji"></a>

## DJI · 摄影设备选型

**Match a camera to a shot**　·　`Coast` → `24 mm`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png" width="49%" align="top" alt="DJI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png" width="49%" align="top" alt="DJI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png" width="100%" align="top" alt="DJI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png" width="100%" align="top" alt="DJI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-dji)

</details>

Keep the frame and its capture settings together. Use a contact sheet to compare focal lengths without losing which camera took each shot. 对照样片时把机身和镜头参数固定在各自照片下，当前场景单独标记。

<details>
<summary>Try both pages · 试一试　Coast</summary>

A videographer choosing a coastal shot needs the lens details that belong to that frame.

方形样片紧邻拍摄参数，切换场景后设备与镜头同步变化。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Shoot notes**，按 Esc 返回，核对操作结果是否保留。

切到海岸画面，对照两台设备，回到山顶检查镜头和曝光值。

`Coast` → `Compare shots` → `Summit`

**UX.md**　`Compare shots` → `Coast · Air 2`　·　Undo / 返回　`Single frame`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L26)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L29)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-dji) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/dji/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-ghost"></a>

## Ghost · 邮件简报审稿

**Review a newsletter draft**　·　`Send test` → `Preview sent to editor`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png" width="49%" align="top" alt="Ghost · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png" width="49%" align="top" alt="Ghost · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png" width="100%" align="top" alt="Ghost · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png" width="100%" align="top" alt="Ghost · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ghost)

</details>

Separate test delivery from the subscriber count. Keep the full audience visibly pending after the editor receives the test. 核对测试与正式收件范围，试发后订阅者投递数仍为零。

<details>
<summary>Try both pages · 试一试　Send test</summary>

An editor testing a newsletter needs confirmation that subscribers have yet to receive it.

正文与发送区分离，测试投递和全量发送显示不同受众与状态。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Publication**，按 Esc 返回，核对操作结果是否保留。

发送测试邮件，核对正式受众计数，再重置测试。

`Send test` → `Audit recipients` → `Close audit` → `Reset test`

**UX.md**　`Audit recipients` → `0 of 1,208`　·　Undo / 返回　`Close audit`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L34)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L49)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-ghost) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/ghost/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-hp"></a>

## HP · 设备支持查询

**Find support for a device**　·　`Studio 14` → `Driver 14B`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png" width="49%" align="top" alt="HP · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png" width="49%" align="top" alt="HP · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png" width="100%" align="top" alt="HP · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png" width="100%" align="top" alt="HP · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-hp)

</details>

Tie the package check to model and OS together. Update the package identifier when the model changes so old downloads cannot carry over. 型号与系统共同决定驱动包，换机后复核包名，防止沿用旧下载。

<details>
<summary>Try both pages · 试一试　Studio 14</summary>

A technician needs the driver for a visually similar laptop with a different model number.

蓝色查询入口先确认设备和系统，切换型号时清除旧下载项。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Installation notes**，按 Esc 返回，核对操作结果是否保留。

核对十三代驱动，改选十四代，确认系统和包编号，切回检查旧值。

`Verify package` → `Studio 14` → `Studio 13`

**UX.md**　`Verify package` → `13 → 13A`　·　Undo / 返回　`Close package check`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L45)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L69)

[03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-hp) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/hp/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-ibm"></a>

## IBM · 跨行比较监测批次

**Compare monitoring runs**　·　`Search visibility` → `Task #2`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design.png" width="49%" align="top" alt="IBM · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design-ux.png" width="49%" align="top" alt="IBM · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design.png" width="100%" align="top" alt="IBM · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design-ux.png" width="100%" align="top" alt="IBM · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ibm)

</details>

Keep task names as the row entry and compare planned versus remaining work by model. Leave editing out of running rows. 用任务名进入详情，在表格原位切换剩余题数。运行中不放编辑和删除入口。

<details>
<summary>Try both pages · 试一试　Search visibility</summary>

Compare both batches, filter to Atlas, open the completed task and cancel a rename. Clear the filter and inspect the running task.

不用逐个进入详情就能判断进度。维护动作只作用于已核对的任务，取消后仍然回到原来的筛选结果。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Monitoring plan**，按 Esc 返回，核对操作结果是否保留。

先比较剩余题数，再筛选 Atlas。打开已完成的任务，清空名称触发校验，取消并返回。核对原名、查询条件和焦点，再验证运行中任务没有改名按钮。

**UX.md**　`Show remaining questions` → `8 left`　·　Undo / 返回　`Show progress`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/ibm.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/ibm.js#L1)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-ibm) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/ibm/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-nvidia"></a>

## NVIDIA · 性能基准对比

**Compare benchmark results**　·　`Compare 4K` → `Different resolutions`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png" width="49%" align="top" alt="NVIDIA · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png" width="49%" align="top" alt="NVIDIA · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png" width="100%" align="top" alt="NVIDIA · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png" width="100%" align="top" alt="NVIDIA · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nvidia)

</details>

Calculate a frame-rate gap only at matched resolution. Suspend the result while showing why a mixed-resolution ranking would mislead. 同分辨率才显示帧率差，切到 4K 后立即撤下旧差值并说明条件不一致。

<details>
<summary>Try both pages · 试一试　Compare 4K</summary>

A workstation buyer wants to compare frame rates without rewarding a lower resolution.

黑色标题下用白底对齐性能条，测试条件不同先标差异再比较。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Test setup**，按 Esc 返回，核对操作结果是否保留。

先算差距，切换到不同分辨率，确认排名暂停，再恢复相同条件。

`Calculate FPS gap` → `Compare 4K` → `Match resolution`

**UX.md**　`Calculate FPS gap` → `9 fps`　·　Undo / 返回　`Hide gap`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L59)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L84)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-nvidia) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/nvidia/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-oura"></a>

## Oura · 每日趋势回顾

**Review a daily trend**　·　`Remove Wednesday` → `Wednesday missing`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png" width="49%" align="top" alt="Oura · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png" width="49%" align="top" alt="Oura · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png" width="100%" align="top" alt="Oura · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png" width="100%" align="top" alt="Oura · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-oura)

</details>

Pair the visual week with a count of recorded days. Retain the missing day in the sequence and exclude it from coverage. 用覆盖天数解释缺测，周三仍占原位置，缺失值不会按零计算。

<details>
<summary>Try both pages · 试一试　Remove Wednesday</summary>

A wearer reviewing a week wants to tell a missing recording from a measured low point.

大地色摘要联动日期，缺测保留断点并说明原因。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Coverage**，按 Esc 返回，核对操作结果是否保留。

移除周三记录，查覆盖天数，恢复后检查空缺已填。

`Remove Wednesday` → `Check coverage` → `Restore reading`

**UX.md**　`Check coverage` → `7 of 7 days`　·　Undo / 返回　`Close coverage`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L70)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L95)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-oura) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/oura/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-pinterest"></a>

## Pinterest · 灵感素材收藏

**Collect visual references**　·　`Save to Travel` → `Saved to Travel`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png" width="49%" align="top" alt="Pinterest · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png" width="49%" align="top" alt="Pinterest · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png" width="100%" align="top" alt="Pinterest · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png" width="100%" align="top" alt="Pinterest · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-pinterest)

</details>

Inspect the Travel board without unmounting the gallery. Update membership immediately as the Harbor image is saved or removed. 在瀑布流原位预览旅行收藏夹，保存和移除港口图时同步更新。

<details>
<summary>Try both pages · 试一试　Save to Travel</summary>

A traveler collecting inspiration needs to verify that Harbor reached the intended board.

瀑布流保留可聚焦收藏入口，预览返回按图片标识恢复位置。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Board notes**，按 Esc 返回，核对操作结果是否保留。

查看旅行画板，返回保存海港图，再次查看，撤销后确认画板内容。

`Preview Travel board` → `Close board` → `Save to Travel` → `Preview Travel board` → `Undo save`

**UX.md**　`Preview Travel board` → `No Harbor pin`　·　Undo / 返回　`Close board`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L92)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L115)

[14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/pinterest/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-playstation"></a>

## PlayStation · 游戏版本内容核对

**Check game edition contents**　·　`Previous console` → `Expansion unavailable`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png" width="49%" align="top" alt="PlayStation · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png" width="49%" align="top" alt="PlayStation · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png" width="100%" align="top" alt="PlayStation · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png" width="100%" align="top" alt="PlayStation · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-playstation)

</details>

Let a buyer focus on edition differences. Preserve hardware selection and explain when the extra content cannot run. 比较版本时隐藏相同内容，切换旧主机后不能把不兼容扩展算成增值内容。

<details>
<summary>Try both pages · 试一试　Previous console</summary>

A returning player wants to know whether a premium edition includes usable content on an older console.

明暗章节间集中对齐平台和版本内容，切换平台解释不可用附加项。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Edition guide**，按 Esc 返回，核对操作结果是否保留。

只看版本差别，换成旧主机，核对扩展支持情况，再切回。

`Edition differences` → `Previous console` → `Current console`

**UX.md**　`Edition differences` → `Expansion only`　·　Undo / 返回　`Full contents`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L104)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L126)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-playstation) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/playstation/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-spacex"></a>

## SpaceX · 任务时间线跟踪

**Track a mission timeline**　·　`Delay 30 min` → `14:30 UTC`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png" width="49%" align="top" alt="SpaceX · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png" width="49%" align="top" alt="SpaceX · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png" width="100%" align="top" alt="SpaceX · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png" width="100%" align="top" alt="SpaceX · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-spacex)

</details>

Attach a time conversion to the mission clock independently of video. Propagate schedule changes to both zones together. 在暂停视频时也能查看北京时间，延期后两地时钟同步更新。

<details>
<summary>Try both pages · 试一试　Delay 30 min</summary>

A viewer following a delayed launch needs to update a local reminder without resuming video.

黑色影像下保留独立时间线，暂停视频后仍可查看延期状态和时区。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Flight plan**，按 Esc 返回，核对操作结果是否保留。

显示北京时间，模拟延后半小时，再查看原时间并核对两个时区。

`Add Beijing time` → `Delay 30 min` → `View original time`

**UX.md**　`Add Beijing time` → `22:00`　·　Undo / 返回　`UTC only`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L116)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L140)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-spacex) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spacex/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-spotify"></a>

## Spotify · 播放队列排序

**Reorder a playback queue**　·　`Move Echo to next` → `Next · Echo`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png" width="49%" align="top" alt="Spotify · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png" width="49%" align="top" alt="Spotify · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png" width="100%" align="top" alt="Spotify · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png" width="100%" align="top" alt="Spotify · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-spotify)

</details>

Use a compact now-playing view while rearranging the queue. Preserve the playhead and cover identity throughout an undo. 折叠封面后仍保留当前曲目与进度，重排或撤销只更新接下来播放的歌曲。

<details>
<summary>Try both pages · 试一试　Move Echo to next</summary>

A listener wants Echo next without restarting Orbit.

深色队列固定当前播放栏，调整下一首不打断播放进度。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Session**，按 Esc 返回，核对操作结果是否保留。

缩起播放器，把 Echo 提到下一首，撤销后检查播放位置。

`Compact player` → `Move Echo to next` → `Undo move`

**UX.md**　`Compact player` → `Now playing · Orbit`　·　Undo / 返回　`Expand cover`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L127)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L151)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-spotify) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spotify/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-suno"></a>

## Suno · 生成歌曲多版本试听

**Compare generated takes**　·　`Take B` → `Clamped to 00:24`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png" width="49%" align="top" alt="Suno · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png" width="49%" align="top" alt="Suno · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png" width="100%" align="top" alt="Suno · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png" width="100%" align="top" alt="Suno · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-suno)

</details>

Offer a common zero point for auditioning takes of unequal length. Restore the original listening position only within the current duration. 从同一起点比对两段试听，返回原进度时限制在当前版本时长内。

<details>
<summary>Try both pages · 试一试　Take B</summary>

A songwriter switching takes needs a valid time inside the shorter recording.

深色试听区按提示词归组，切换短版本时校正进度并停止旧音频。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Recording notes**，按 Esc 返回，核对操作结果是否保留。

切到短版本，核对播放头截断位置，从头试听，再恢复进度。

`Take B` → `Audition from start` → `Restore playhead`

**UX.md**　`Audition from start` → `00:00 / 01:00`　·　Undo / 返回　`Restore playhead`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L139)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L169)

[03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-suno) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/suno/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-theverge"></a>

## The Verge · 科技资讯速览

**Scan a technology news feed**　·　`Refresh lead` → `New lead`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png" width="49%" align="top" alt="The Verge · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png" width="49%" align="top" alt="The Verge · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png" width="100%" align="top" alt="The Verge · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png" width="100%" align="top" alt="The Verge · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-theverge)

</details>

Pin a story by its publication time in the reading list. Keep it reachable even as the large cover headline changes. 把时间流中正在看的文章加入稍后阅读，头条更新时保留原标题与时间。

<details>
<summary>Try both pages · 试一试　Refresh lead</summary>

A reader saving a morning story wants to find it after the lead changes.

粗重标题突出头条，时间流紧凑排列，头条更新不打断旧文返回。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **More stories**，按 Esc 返回，核对操作结果是否保留。

收藏九点十八分文章，刷新头条，找回收藏并还原旧版头条。

`Save 09:18 story` → `Refresh lead` → `Older lead`

**UX.md**　`Save 09:18 story` → `Saved · 09:18`　·　Undo / 返回　`Remove saved story`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L150)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L190)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-theverge) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/theverge/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-threads"></a>

## Threads · 社交回复链阅读

**Read a reply chain**　·　`Show earlier replies` → `Nora replied`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png" width="49%" align="top" alt="Threads · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png" width="49%" align="top" alt="Threads · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png" width="100%" align="top" alt="Threads · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png" width="100%" align="top" alt="Threads · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-threads)

</details>

Attach the composer to Robin’s reply. Keep the author and the in-progress text together when older replies expand above it. 把回复框绑定 Robin，展开上方旧回复后保留收件人和草稿。

<details>
<summary>Try both pages · 试一试　Show earlier replies</summary>

A participant replying to Robin wants to read older contributions without retargeting the draft.

细线分隔回复，保留父帖，展开上方分支不改变当前阅读锚点。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Conversation details**，按 Esc 返回，核对操作结果是否保留。

起草给 Robin 的回复，展开前文再收起，核对草稿对象。

`Reply to Robin` → `Show earlier replies` → `Hide earlier replies`

**UX.md**　`Reply to Robin` → `Draft for Robin`　·　Undo / 返回　`Hide reply`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L164)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L201)

[01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-threads) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/threads/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-uber"></a>

## Uber · 上车点确认

**Confirm a pickup point**　·　`East entrance` → `Gate E`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png" width="49%" align="top" alt="Uber · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png" width="49%" align="top" alt="Uber · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png" width="100%" align="top" alt="Uber · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png" width="100%" align="top" alt="Uber · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-uber)

</details>

Offer a textual pickup card keyed to the active gate. Recompute the landmark and direction on entrance change before sharing. 按当前入口生成可读上车说明，切换后同步更新方向、站点和地标。

<details>
<summary>Try both pages · 试一试　East entrance</summary>

A rider at a station needs a pickup gate identifiable from words as well as the map.

黑白地址栏联动地图与入口，文字选择也能更换上车点。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Location details**，按 Esc 返回，核对操作结果是否保留。

切到东门，预览接车说明，再切到西门确认路标和地址。

`East entrance` → `Preview pickup note` → `West entrance`

**UX.md**　`Preview pickup note` → `West · Bus stop`　·　Undo / 返回　`Return to map`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L175)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L211)

[03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-uber) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/uber/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-vodafone"></a>

## Vodafone · 通信套餐余量核对

**Check mobile plan allowances**　·　`May cycle` → `Resets June 1`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png" width="49%" align="top" alt="Vodafone · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png" width="49%" align="top" alt="Vodafone · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png" width="100%" align="top" alt="Vodafone · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png" width="100%" align="top" alt="Vodafone · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-vodafone)

</details>

Compare cycles as signed changes in each allowance’s own unit. Reverse the signs when the selected period changes. 按各自单位计算与另一周期的差值，切换月份后同步翻转差值方向。

<details>
<summary>Try both pages · 试一试　May cycle</summary>

A subscriber comparing cycles wants to distinguish remaining roaming data from domestic allowance.

白底分列流量、分钟与漫游额度，各自显示单位和重置日期。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Plan details**，按 Esc 返回，核对操作结果是否保留。

切到五月，查看两期差异，再回四月核对变化方向和单位。

`May cycle` → `Compare cycles` → `April cycle`

**UX.md**　`Compare cycles` → `−14 GB`　·　Undo / 返回　`Single cycle`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L187)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L229)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-vodafone) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/vodafone/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-wired"></a>

## WIRED · 长篇专题阅读

**Read a long feature**　·　`Open exhibit 3` → `Exhibit 3 · Source values`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design.png" width="49%" align="top" alt="WIRED · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png" width="49%" align="top" alt="WIRED · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design.png" width="100%" align="top" alt="WIRED · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png" width="100%" align="top" alt="WIRED · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-wired)

</details>

Bring the weekly increase into the paragraph. Keep the exhibit reachable for readers who want to verify the subtraction for each corridor. 在原段落核对每周班次增量，展开图表后可对照两条线路的原始年份数据。

<details>
<summary>Try both pages · 试一试　Open exhibit 3</summary>

A reader checking a magazine claim needs to return to the paragraph after consulting raw values.

黑白杂志标题配章节锚点，放大插图后回到引用段落。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Reporting notes**，按 Esc 返回，核对操作结果是否保留。

打开图三，核对北区增长，再回到引文段落。

`Open exhibit 3` → `Compare growth` → `Hide growth` → `Return to paragraph`

**UX.md**　`Compare growth` → `North +13`　·　Undo / 返回　`Hide growth`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L199)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L248)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-wired) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/wired/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
