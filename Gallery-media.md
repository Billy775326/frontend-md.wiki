[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Media & Consumer Tech · 媒体与消费科技

<a name="examples"></a>

<details>
<summary>Browse 19 examples · 按任务选择示例（19）</summary>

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

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## 1win · 实时赛程跟踪

**Follow a live fixture board**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/1win/UX.md)

**User journey · 用户旅程**　A spectator following one pitch needs to stay on that fixture when another score changes.

**体验目标**　深色密集赛程用文字配状态色，比分刷新后固定当前赛事与焦点。

Both images show the result of **Refresh scores**. 两版在同一步截图，其他操作见下方试走路径。

Follow one fixture by pitch ID through a score update. Let the reader isolate City and Park without losing the surrounding schedule.

**Base example · 基础示例**　`Refresh scores` → `Orchard 2`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/1win-design.png)

**Same action · 同一步操作**　`Refresh scores` → `Orchard 2`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/1win-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![1win · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png) | [![1win · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Refresh scores</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Matchday**，按 Esc 返回，核对操作结果是否保留。

刷新比分，锁定二号场地，重放开场数据，确认关注对象没有跟随名次移动。

`Refresh scores` → `Follow pitch 02` → `Replay scores`

**UX.md**　`Follow pitch 02` → `Pitch 02 · 63′`　·　Undo / 返回　`All fixtures`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-1win) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L1) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

## Al Jazeera · 突发事件跟进

**Follow a developing story**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/aljazeera/UX.md)

**User journey · 用户旅程**　A commuter reading an earlier dispatch wants to see what happened next without losing the update they were reading.

**体验目标**　橙色栏目条标出直播更新，阅读旧消息时先提示条数，主动加载后再插入。

Both images show the result of **Show 3 updates**. 两版在同一步截图，其他操作见下方试走路径。

Let a reader mark the current bulletin before loading updates. Keep the earlier headline directly reachable as newer entries arrive.

**Base example · 基础示例**　`Show 3 updates` → `10:45`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/aljazeera-design.png)

**Same action · 同一步操作**　`Show 3 updates` → `10:45`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/aljazeera-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Al Jazeera · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design.png) | [![Al Jazeera · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Show 3 updates</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Background**，按 Esc 返回，核对操作结果是否保留。

标记十点半消息，载入三条更新，找回标记并收起新增内容。

`Mark 10:30` → `Show 3 updates` → `Hide new entries`

**UX.md**　`Mark 10:30` → `Marked · 10:30`　·　Undo / 返回　`Remove marker`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L18)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L16) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

## Apple · 产品配置选择

**Compare product configurations**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/apple/UX.md)

**User journey · 用户旅程**　Choose 512 GB, inspect the finish, open the review and return to the gallery. Verify the storage and finish together.

**体验目标**　看外观、比容量、复核选择是同一段体验。切换角度和返回展台不会改变选择，复核也不会创建订单。

Both images show the result of **512 GB**. 两版在同一步截图，其他操作见下方试走路径。

Compare storage without repeating shared finishes and screen specifications. Keep the chosen capacity next to its relative size.

**Base example · 基础示例**　`512 GB` → `512 GB selected`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/apple-design.png)

**Same action · 同一步操作**　`512 GB` → `512 GB selected`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/apple-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Apple · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png) | [![Apple · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png) |

<details>
<summary>Try both pages · 试一试　512 GB</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Specifications**，按 Esc 返回，核对操作结果是否保留。

选 512 GB，查看两档的差异，切到背面后复核配置。返回时验证机身角度、银色和容量都保留。

Choose 512 GB, inspect the finish, open the review and return to the gallery. Verify the storage and finish together.

**UX.md**　`Compare storage` → `Twice the space`　·　Undo / 返回　`Close storage comparison`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/apple.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-apple) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/apple.js#L1) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## DJI · 摄影设备选型

**Match a camera to a shot**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/dji/UX.md)

**User journey · 用户旅程**　A videographer choosing a coastal shot needs the lens details that belong to that frame.

**体验目标**　方形样片紧邻拍摄参数，切换场景后设备与镜头同步变化。

Both images show the result of **Coast**. 两版在同一步截图，其他操作见下方试走路径。

Keep the frame and its capture settings together. Use a contact sheet to compare focal lengths without losing which camera took each shot.

**Base example · 基础示例**　`Coast` → `24 mm`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dji-design.png)

**Same action · 同一步操作**　`Coast` → `24 mm`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dji-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![DJI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png) | [![DJI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Coast</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Shoot notes**，按 Esc 返回，核对操作结果是否保留。

切到海岸画面，对照两台设备，回到山顶检查镜头和曝光值。

`Coast` → `Compare shots` → `Summit`

**UX.md**　`Compare shots` → `Coast · Air 2`　·　Undo / 返回　`Single frame`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L29)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-dji) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L26) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Ghost · 邮件简报审稿

**Review a newsletter draft**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/ghost/UX.md)

**User journey · 用户旅程**　An editor testing a newsletter needs confirmation that subscribers have yet to receive it.

**体验目标**　正文与发送区分离，测试投递和全量发送显示不同受众与状态。

Both images show the result of **Send test**. 两版在同一步截图，其他操作见下方试走路径。

Separate test delivery from the subscriber count. Keep the full audience visibly pending after the editor receives the test.

**Base example · 基础示例**　`Send test` → `Preview sent to editor`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ghost-design.png)

**Same action · 同一步操作**　`Send test` → `Preview sent to editor`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ghost-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Ghost · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png) | [![Ghost · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Send test</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Publication**，按 Esc 返回，核对操作结果是否保留。

发送测试邮件，核对正式受众计数，再重置测试。

`Send test` → `Audit recipients` → `Close audit` → `Reset test`

**UX.md**　`Audit recipients` → `0 of 1,208`　·　Undo / 返回　`Close audit`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L49)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ghost) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L34) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## HP · 设备支持查询

**Find support for a device**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/hp/UX.md)

**User journey · 用户旅程**　A technician needs the driver for a visually similar laptop with a different model number.

**体验目标**　蓝色查询入口先确认设备和系统，切换型号时清除旧下载项。

Both images show the result of **Studio 14**. 两版在同一步截图，其他操作见下方试走路径。

Tie the package check to model and OS together. Update the package identifier when the model changes so old downloads cannot carry over.

**Base example · 基础示例**　`Studio 14` → `Driver 14B`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hp-design.png)

**Same action · 同一步操作**　`Studio 14` → `Driver 14B`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hp-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![HP · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png) | [![HP · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Studio 14</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Installation notes**，按 Esc 返回，核对操作结果是否保留。

核对十三代驱动，改选十四代，确认系统和包编号，切回检查旧值。

`Verify package` → `Studio 14` → `Studio 13`

**UX.md**　`Verify package` → `13 → 13A`　·　Undo / 返回　`Close package check`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L69)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-hp) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L45) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## IBM · 跨行比较监测批次

**Compare monitoring runs**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/ibm/UX.md)

**User journey · 用户旅程**　Compare both batches, filter to Atlas, open the completed task and cancel a rename. Clear the filter and inspect the running task.

**体验目标**　不用逐个进入详情就能判断进度。维护动作只作用于已核对的任务，取消后仍然回到原来的筛选结果。

Both images show the result of **Search visibility**. 两版在同一步截图，其他操作见下方试走路径。

Keep task names as the row entry and compare planned versus remaining work by model. Leave editing out of running rows.

**Base example · 基础示例**　`Search visibility` → `Task #2`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ibm-design.png)

**Same action · 同一步操作**　`Search visibility` → `Task #2`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ibm-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![IBM · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design.png) | [![IBM · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Search visibility</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Monitoring plan**，按 Esc 返回，核对操作结果是否保留。

先比较剩余题数，再筛选 Atlas。打开已完成的任务，清空名称触发校验，取消并返回。核对原名、查询条件和焦点，再验证运行中任务没有改名按钮。

Compare both batches, filter to Atlas, open the completed task and cancel a rename. Clear the filter and inspect the running task.

**UX.md**　`Show remaining questions` → `8 left`　·　Undo / 返回　`Show progress`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/ibm.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ibm) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/ibm.js#L1) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## NVIDIA · 性能基准对比

**Compare benchmark results**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/nvidia/UX.md)

**User journey · 用户旅程**　A workstation buyer wants to compare frame rates without rewarding a lower resolution.

**体验目标**　黑色标题下用白底对齐性能条，测试条件不同先标差异再比较。

Both images show the result of **Compare 4K**. 两版在同一步截图，其他操作见下方试走路径。

Calculate a frame-rate gap only at matched resolution. Suspend the result while showing why a mixed-resolution ranking would mislead.

**Base example · 基础示例**　`Compare 4K` → `Different resolutions`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nvidia-design.png)

**Same action · 同一步操作**　`Compare 4K` → `Different resolutions`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nvidia-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![NVIDIA · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png) | [![NVIDIA · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Compare 4K</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Test setup**，按 Esc 返回，核对操作结果是否保留。

先算差距，切换到不同分辨率，确认排名暂停，再恢复相同条件。

`Calculate FPS gap` → `Compare 4K` → `Match resolution`

**UX.md**　`Calculate FPS gap` → `9 fps`　·　Undo / 返回　`Hide gap`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L84)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nvidia) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L59) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Oura · 每日趋势回顾

**Review a daily trend**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/oura/UX.md)

**User journey · 用户旅程**　A wearer reviewing a week wants to tell a missing recording from a measured low point.

**体验目标**　大地色摘要联动日期，缺测保留断点并说明原因。

Both images show the result of **Remove Wednesday**. 两版在同一步截图，其他操作见下方试走路径。

Pair the visual week with a count of recorded days. Retain the missing day in the sequence and exclude it from coverage.

**Base example · 基础示例**　`Remove Wednesday` → `Wednesday missing`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/oura-design.png)

**Same action · 同一步操作**　`Remove Wednesday` → `Wednesday missing`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/oura-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Oura · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png) | [![Oura · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Remove Wednesday</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Coverage**，按 Esc 返回，核对操作结果是否保留。

移除周三记录，查覆盖天数，恢复后检查空缺已填。

`Remove Wednesday` → `Check coverage` → `Restore reading`

**UX.md**　`Check coverage` → `7 of 7 days`　·　Undo / 返回　`Close coverage`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L95)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-oura) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L70) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Pinterest · 灵感素材收藏

**Collect visual references**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/pinterest/UX.md)

**User journey · 用户旅程**　A traveler collecting inspiration needs to verify that Harbor reached the intended board.

**体验目标**　瀑布流保留可聚焦收藏入口，预览返回按图片标识恢复位置。

Both images show the result of **Save to Travel**. 两版在同一步截图，其他操作见下方试走路径。

Inspect the Travel board without unmounting the gallery. Update membership immediately as the Harbor image is saved or removed.

**Base example · 基础示例**　`Save to Travel` → `Saved to Travel`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/pinterest-design.png)

**Same action · 同一步操作**　`Save to Travel` → `Saved to Travel`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/pinterest-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Pinterest · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png) | [![Pinterest · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Save to Travel</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Board notes**，按 Esc 返回，核对操作结果是否保留。

查看旅行画板，返回保存海港图，再次查看，撤销后确认画板内容。

`Preview Travel board` → `Close board` → `Save to Travel` → `Preview Travel board` → `Undo save`

**UX.md**　`Preview Travel board` → `No Harbor pin`　·　Undo / 返回　`Close board`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L115)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L92) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

## PlayStation · 游戏版本内容核对

**Check game edition contents**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/playstation/UX.md)

**User journey · 用户旅程**　A returning player wants to know whether a premium edition includes usable content on an older console.

**体验目标**　明暗章节间集中对齐平台和版本内容，切换平台解释不可用附加项。

Both images show the result of **Previous console**. 两版在同一步截图，其他操作见下方试走路径。

Let a buyer focus on edition differences. Preserve hardware selection and explain when the extra content cannot run.

**Base example · 基础示例**　`Previous console` → `Expansion unavailable`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/playstation-design.png)

**Same action · 同一步操作**　`Previous console` → `Expansion unavailable`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/playstation-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![PlayStation · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png) | [![PlayStation · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Previous console</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Edition guide**，按 Esc 返回，核对操作结果是否保留。

只看版本差别，换成旧主机，核对扩展支持情况，再切回。

`Edition differences` → `Previous console` → `Current console`

**UX.md**　`Edition differences` → `Expansion only`　·　Undo / 返回　`Full contents`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L126)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-playstation) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L104) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## SpaceX · 任务时间线跟踪

**Track a mission timeline**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spacex/UX.md)

**User journey · 用户旅程**　A viewer following a delayed launch needs to update a local reminder without resuming video.

**体验目标**　黑色影像下保留独立时间线，暂停视频后仍可查看延期状态和时区。

Both images show the result of **Delay 30 min**. 两版在同一步截图，其他操作见下方试走路径。

Attach a time conversion to the mission clock independently of video. Propagate schedule changes to both zones together.

**Base example · 基础示例**　`Delay 30 min` → `14:30 UTC`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spacex-design.png)

**Same action · 同一步操作**　`Delay 30 min` → `14:30 UTC`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spacex-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![SpaceX · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design.png) | [![SpaceX · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Delay 30 min</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Flight plan**，按 Esc 返回，核对操作结果是否保留。

显示北京时间，模拟延后半小时，再查看原时间并核对两个时区。

`Add Beijing time` → `Delay 30 min` → `View original time`

**UX.md**　`Add Beijing time` → `22:00`　·　Undo / 返回　`UTC only`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L140)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-spacex) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L116) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Spotify · 播放队列排序

**Reorder a playback queue**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/spotify/UX.md)

**User journey · 用户旅程**　A listener wants Echo next without restarting Orbit.

**体验目标**　深色队列固定当前播放栏，调整下一首不打断播放进度。

Both images show the result of **Move Echo to next**. 两版在同一步截图，其他操作见下方试走路径。

Use a compact now-playing view while rearranging the queue. Preserve the playhead and cover identity throughout an undo.

**Base example · 基础示例**　`Move Echo to next` → `Next · Echo`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spotify-design.png)

**Same action · 同一步操作**　`Move Echo to next` → `Next · Echo`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/spotify-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Spotify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design.png) | [![Spotify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Move Echo to next</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Session**，按 Esc 返回，核对操作结果是否保留。

缩起播放器，把 Echo 提到下一首，撤销后检查播放位置。

`Compact player` → `Move Echo to next` → `Undo move`

**UX.md**　`Compact player` → `Now playing · Orbit`　·　Undo / 返回　`Expand cover`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L151)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-spotify) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L127) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Suno · 生成歌曲多版本试听

**Compare generated takes**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/suno/UX.md)

**User journey · 用户旅程**　A songwriter switching takes needs a valid time inside the shorter recording.

**体验目标**　深色试听区按提示词归组，切换短版本时校正进度并停止旧音频。

Both images show the result of **Take B**. 两版在同一步截图，其他操作见下方试走路径。

Offer a common zero point for auditioning takes of unequal length. Restore the original listening position only within the current duration.

**Base example · 基础示例**　`Take B` → `Clamped to 00:24`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/suno-design.png)

**Same action · 同一步操作**　`Take B` → `Clamped to 00:24`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/suno-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Suno · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png) | [![Suno · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Take B</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Recording notes**，按 Esc 返回，核对操作结果是否保留。

切到短版本，核对播放头截断位置，从头试听，再恢复进度。

`Take B` → `Audition from start` → `Restore playhead`

**UX.md**　`Audition from start` → `00:00 / 01:00`　·　Undo / 返回　`Restore playhead`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L169)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-suno) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L139) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## The Verge · 科技资讯速览

**Scan a technology news feed**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/theverge/UX.md)

**User journey · 用户旅程**　A reader saving a morning story wants to find it after the lead changes.

**体验目标**　粗重标题突出头条，时间流紧凑排列，头条更新不打断旧文返回。

Both images show the result of **Refresh lead**. 两版在同一步截图，其他操作见下方试走路径。

Pin a story by its publication time in the reading list. Keep it reachable even as the large cover headline changes.

**Base example · 基础示例**　`Refresh lead` → `New lead`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/theverge-design.png)

**Same action · 同一步操作**　`Refresh lead` → `New lead`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/theverge-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![The Verge · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png) | [![The Verge · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Refresh lead</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **More stories**，按 Esc 返回，核对操作结果是否保留。

收藏九点十八分文章，刷新头条，找回收藏并还原旧版头条。

`Save 09:18 story` → `Refresh lead` → `Older lead`

**UX.md**　`Save 09:18 story` → `Saved · 09:18`　·　Undo / 返回　`Remove saved story`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L190)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-theverge) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L150) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Threads · 社交回复链阅读

**Read a reply chain**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/threads/UX.md)

**User journey · 用户旅程**　A participant replying to Robin wants to read older contributions without retargeting the draft.

**体验目标**　细线分隔回复，保留父帖，展开上方分支不改变当前阅读锚点。

Both images show the result of **Show earlier replies**. 两版在同一步截图，其他操作见下方试走路径。

Attach the composer to Robin’s reply. Keep the author and the in-progress text together when older replies expand above it.

**Base example · 基础示例**　`Show earlier replies` → `Nora replied`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/threads-design.png)

**Same action · 同一步操作**　`Show earlier replies` → `Nora replied`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/threads-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Threads · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png) | [![Threads · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Show earlier replies</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Conversation details**，按 Esc 返回，核对操作结果是否保留。

起草给 Robin 的回复，展开前文再收起，核对草稿对象。

`Reply to Robin` → `Show earlier replies` → `Hide earlier replies`

**UX.md**　`Reply to Robin` → `Draft for Robin`　·　Undo / 返回　`Hide reply`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L201)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-threads) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L164) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [↑ Index · 目录](#user-content-examples)

## Uber · 上车点确认

**Confirm a pickup point**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/uber/UX.md)

**User journey · 用户旅程**　A rider at a station needs a pickup gate identifiable from words as well as the map.

**体验目标**　黑白地址栏联动地图与入口，文字选择也能更换上车点。

Both images show the result of **East entrance**. 两版在同一步截图，其他操作见下方试走路径。

Offer a textual pickup card keyed to the active gate. Recompute the landmark and direction on entrance change before sharing.

**Base example · 基础示例**　`East entrance` → `Gate E`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/uber-design.png)

**Same action · 同一步操作**　`East entrance` → `Gate E`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/uber-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Uber · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png) | [![Uber · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png) |

<details>
<summary>Try both pages · 试一试　East entrance</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Location details**，按 Esc 返回，核对操作结果是否保留。

切到东门，预览接车说明，再切到西门确认路标和地址。

`East entrance` → `Preview pickup note` → `West entrance`

**UX.md**　`Preview pickup note` → `West · Bus stop`　·　Undo / 返回　`Return to map`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L211)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-uber) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L175) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Vodafone · 通信套餐余量核对

**Check mobile plan allowances**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/vodafone/UX.md)

**User journey · 用户旅程**　A subscriber comparing cycles wants to distinguish remaining roaming data from domestic allowance.

**体验目标**　白底分列流量、分钟与漫游额度，各自显示单位和重置日期。

Both images show the result of **May cycle**. 两版在同一步截图，其他操作见下方试走路径。

Compare cycles as signed changes in each allowance’s own unit. Reverse the signs when the selected period changes.

**Base example · 基础示例**　`May cycle` → `Resets June 1`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vodafone-design.png)

**Same action · 同一步操作**　`May cycle` → `Resets June 1`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vodafone-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Vodafone · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png) | [![Vodafone · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png) |

<details>
<summary>Try both pages · 试一试　May cycle</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Plan details**，按 Esc 返回，核对操作结果是否保留。

切到五月，查看两期差异，再回四月核对变化方向和单位。

`May cycle` → `Compare cycles` → `April cycle`

**UX.md**　`Compare cycles` → `−14 GB`　·　Undo / 返回　`Single cycle`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L229)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-vodafone) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L187) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## WIRED · 长篇专题阅读

**Read a long feature**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/wired/UX.md)

**User journey · 用户旅程**　A reader checking a magazine claim needs to return to the paragraph after consulting raw values.

**体验目标**　黑白杂志标题配章节锚点，放大插图后回到引用段落。

Both images show the result of **Open exhibit 3**. 两版在同一步截图，其他操作见下方试走路径。

Bring the weekly increase into the paragraph. Keep the exhibit reachable for readers who want to verify the subtraction for each corridor.

**Base example · 基础示例**　`Open exhibit 3` → `Exhibit 3 · Source values`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wired-design.png)

**Same action · 同一步操作**　`Open exhibit 3` → `Exhibit 3 · Source values`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/wired-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![WIRED · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design.png) | [![WIRED · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Open exhibit 3</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Reporting notes**，按 Esc 返回，核对操作结果是否保留。

打开图三，核对北区增长，再回到引文段落。

`Open exhibit 3` → `Compare growth` → `Hide growth` → `Return to paragraph`

**UX.md**　`Compare growth` → `North +13`　·　Undo / 返回　`Hide growth`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L248)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-wired) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L199) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
