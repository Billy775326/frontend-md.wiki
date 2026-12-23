[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Media & Consumer Tech · 媒体与消费科技

<a name="examples"></a>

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

The first frame illustrates a fictional problem. Open any image to enlarge it. 首图是模拟反例，点击图片可放大。

## 1win · 实时赛程跟踪

**Follow a live fixture board**

Rotating scores hide the pinned game · 轮播切走正在看的比赛

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![1win · Rotating scores hide the pinned game](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-before.png) | ![1win · Refresh scores](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-ui.png) | ![1win · Orchard 2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-ux.png) |

**Try · 试一试**　`Refresh scores` → `Orchard 2`

For a read-only score board, anchor the chosen match and pair live indicators with text and update time.

深色密集赛程用文字配状态色，比分刷新后固定当前赛事与焦点。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-1win) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

## Al Jazeera · 突发事件跟进

**Follow a developing story**

Updates displace the reading position · 新消息挤走正在阅读的段落

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Al Jazeera · Updates displace the reading position](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-before.png) | ![Al Jazeera · Show 3 updates](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-ui.png) | ![Al Jazeera · 10:45](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-ux.png) |

**Try · 试一试**　`Show 3 updates` → `10:45`

Separate verified updates by timestamp. Offer a new-updates control above the current reading position.

橙色栏目条标出直播更新，阅读旧消息时先提示条数，主动加载后再插入。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

## Apple · 产品配置选择

**Compare product configurations**

The gallery hides configuration · 大图遮蔽已选配置

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Apple · The gallery hides configuration](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-before.png) | ![Apple · 512 GB](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-ui.png) | ![Apple · 512 GB selected](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-ux.png) |

**Try · 试一试**　`512 GB` → `512 GB selected`

Keep the current configuration in a concise bar. Align only changed specifications when comparing two variants.

交替明暗展台保留悬浮配置摘要，对比时优先显示差异规格。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-apple) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## DJI · 摄影设备选型

**Match a camera to a shot**

Photos omit capture settings · 样片缺少设备和拍摄参数

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![DJI · Photos omit capture settings](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-before.png) | ![DJI · Coast](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-ui.png) | ![DJI · 24 mm](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-ux.png) |

**Try · 试一试**　`Coast` → `24 mm`

Pair a sample shot with its capture settings and link to the matching hardware configuration.

方形样片紧邻拍摄参数，切换场景后设备与镜头同步变化。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-dji) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Ghost · 邮件简报审稿

**Review a newsletter draft**

Test and full delivery look alike · 测试和正式发送入口容易混淆

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Ghost · Test and full delivery look alike](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-before.png) | ![Ghost · Send test](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-ui.png) | ![Ghost · Preview sent to editor](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-ux.png) |

**Try · 试一试**　`Send test` → `Preview sent to editor`

Keep the reading column clean. Place audience and test delivery in a separate review strip before sending.

正文与发送区分离，测试投递和全量发送显示不同受众与状态。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ghost) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## HP · 设备支持查询

**Find support for a device**

Different models share one list · 下载清单未区分机型

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![HP · Different models share one list](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-before.png) | ![HP · Studio 14](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-ui.png) | ![HP · Driver 14B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-ux.png) |

**Try · 试一试**　`Studio 14` → `Driver 14B`

Accept a model name or identifier, then show the matched product and operating system above relevant resources.

蓝色查询入口先确认设备和系统，切换型号时清除旧下载项。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-hp) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## IBM · 跨行比较监测批次

**Compare monitoring runs**

Duplicate links and competing row actions · 入口重复，低频操作挤占信息列

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![IBM · Duplicate links and competing row actions](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-before.png) | ![IBM · Search visibility](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-ui.png) | ![IBM · Task #2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ibm-ux.png) |

**Try · 试一试**　`Search visibility` → `Task #2`

Use the task name as the single route to its result.

平面表格对齐批次与时间，任务名进入详情，避免重复入口挤占数据列。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ibm) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## NVIDIA · 性能基准对比

**Compare benchmark results**

No setup behind a result · 结果未注明测试配置

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![NVIDIA · No setup behind a result](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-before.png) | ![NVIDIA · Compare 4K](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-ui.png) | ![NVIDIA · Different resolutions](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-ux.png) |

**Try · 试一试**　`Compare 4K` → `Different resolutions`

Use aligned bars for a selected workload. Keep resolution, precision and test setup beside results.

黑色标题下用白底对齐性能条，测试条件不同先标差异再比较。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-nvidia) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Oura · 每日趋势回顾

**Review a daily trend**

Missing readings look continuous · 连续图形隐藏缺测日期

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Oura · Missing readings look continuous](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-before.png) | ![Oura · Remove Wednesday](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-ui.png) | ![Oura · Wednesday missing](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-ux.png) |

**Try · 试一试**　`Remove Wednesday` → `Wednesday missing`

Link a short daily summary to its dated trend points. Show missing readings as gaps with an explanation.

大地色摘要联动日期，缺测保留断点并说明原因。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-oura) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Pinterest · 灵感素材收藏

**Collect visual references**

Hover is the only save path · 收藏只能依靠悬停

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Pinterest · Hover is the only save path](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-before.png) | ![Pinterest · Save to Travel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-ui.png) | ![Pinterest · Saved to Travel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-ux.png) |

**Try · 试一试**　`Save to Travel` → `Saved to Travel`

Keep a visible Save action with a board chooser. Restore the same item after preview even when nearby images load.

瀑布流保留可聚焦收藏入口，预览返回按图片标识恢复位置。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Index · 目录](#user-content-examples)

## PlayStation · 游戏版本内容核对

**Check game edition contents**

Editions lack a feature comparison · 不同版本缺少内容对照

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![PlayStation · Editions lack a feature comparison](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-before.png) | ![PlayStation · Previous console](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-ui.png) | ![PlayStation · Expansion unavailable](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-ux.png) |

**Try · 试一试**　`Previous console` → `Expansion unavailable`

Use one comparison chapter for platform, included content and upgrade conditions. Keep the chosen edition beside the next action.

明暗章节间集中对齐平台和版本内容，切换平台解释不可用附加项。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-playstation) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## SpaceX · 任务时间线跟踪

**Track a mission timeline**

Status depends on video playback · 时间依赖视频播放

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![SpaceX · Status depends on video playback](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-before.png) | ![SpaceX · Delay 30 min](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-ui.png) | ![SpaceX · 14:30 UTC](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spacex-ux.png) |

**Try · 试一试**　`Delay 30 min` → `14:30 UTC`

Give the current milestone a text timeline below the media. Pair countdowns with an absolute time and zone.

黑色影像下保留独立时间线，暂停视频后仍可查看延期状态和时区。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-spacex) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Spotify · 播放队列排序

**Reorder a playback queue**

Current track mixed with upcoming items · 播放中的曲目混在待播列表里

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Spotify · Current track mixed with upcoming items](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-before.png) | ![Spotify · Move Echo to next](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-ui.png) | ![Spotify · Next · Echo](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-ux.png) |

**Try · 试一试**　`Move Echo to next` → `Next · Echo`

Keep the current track and transport fixed while reordering upcoming tracks. Offer keyboard move actions.

深色队列固定当前播放栏，调整下一首不打断播放进度。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-spotify) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Suno · 生成歌曲多版本试听

**Compare generated takes**

Independent players obscure the playhead · 各版本进度相互独立

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Suno · Independent players obscure the playhead](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-before.png) | ![Suno · Take B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-ui.png) | ![Suno · Clamped to 00:24](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-ux.png) |

**Try · 试一试**　`Take B` → `Clamped to 00:24`

Group takes by prompt. Synchronize a single playback position across candidates and keep the chosen take labeled.

深色试听区按提示词归组，切换短版本时校正进度并停止旧音频。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-suno) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## The Verge · 科技资讯速览

**Scan a technology news feed**

Every story competes for the lead · 所有资讯都使用头条层级

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![The Verge · Every story competes for the lead](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-before.png) | ![The Verge · Refresh lead](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-ui.png) | ![The Verge · New lead](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-ux.png) |

**Try · 试一试**　`Refresh lead` → `New lead`

Separate the lead story from a compact chronological stream with explicit times and read state.

粗重标题突出头条，时间流紧凑排列，头条更新不打断旧文返回。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-theverge) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Threads · 社交回复链阅读

**Read a reply chain**

Replies lack their parent · 回复被平铺，缺少父帖关系

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Threads · Replies lack their parent](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-before.png) | ![Threads · Show earlier replies](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-ui.png) | ![Threads · Nora replied](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-ux.png) |

**Try · 试一试**　`Show earlier replies` → `Nora replied`

Show the parent above a focused reply chain. Expand intervening replies on demand and preserve the reading anchor.

细线分隔回复，保留父帖，展开上方分支不改变当前阅读锚点。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-threads) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [↑ Index · 目录](#user-content-examples)

## Uber · 上车点确认

**Confirm a pickup point**

A map pin hides the entrance · 地图定位看不出具体入口

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Uber · A map pin hides the entrance](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-before.png) | ![Uber · East entrance](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-ui.png) | ![Uber · Gate E](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-ux.png) |

**Try · 试一试**　`East entrance` → `Gate E`

Keep the pickup label and address visible while the pin moves. Provide a searchable text alternative to dragging.

黑白地址栏联动地图与入口，文字选择也能更换上车点。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-uber) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Vodafone · 通信套餐余量核对

**Check mobile plan allowances**

Units and renewal periods are mixed · 不同单位被合并成一个百分比

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Vodafone · Units and renewal periods are mixed](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-before.png) | ![Vodafone · May cycle](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-ui.png) | ![Vodafone · Resets June 1](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-ux.png) |

**Try · 试一试**　`May cycle` → `Resets June 1`

Use distinct labeled meters for data, minutes and roaming. Keep the reset date adjacent to each allowance.

白底分列流量、分钟与漫游额度，各自显示单位和重置日期。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-vodafone) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## WIRED · 长篇专题阅读

**Read a long feature**

Figure opens away from the paragraph · 图表与引用段落分开

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![WIRED · Figure opens away from the paragraph](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-before.png) | ![WIRED · Open exhibit 3](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-ui.png) | ![WIRED · Exhibit 3 · Source values](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/wired-ux.png) |

**Try · 试一试**　`Open exhibit 3` → `Exhibit 3 · Source values`

Use a readable body column with section anchors. Place extended captions beside figures with a route back into the argument.

黑白杂志标题配章节锚点，放大插图后回到引用段落。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-wired) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
