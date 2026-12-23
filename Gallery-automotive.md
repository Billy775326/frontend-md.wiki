[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Automotive · 汽车

<a name="examples"></a>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [BMW](https://github.com/Billy775326/frontend-md/wiki/Example-bmw) | Compare vehicle trims · 车型配置级别对比 |
| [BMW M](https://github.com/Billy775326/frontend-md/wiki/Example-bmw-m) | Explore a circuit lap · 赛道圈速分析 |
| [Bugatti](https://github.com/Billy775326/frontend-md/wiki/Example-bugatti) | Inspect craftsmanship details · 工艺细节鉴赏 |
| [Ferrari](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari) | Browse racing heritage · 赛事历史浏览 |
| [Lamborghini](https://github.com/Billy775326/frontend-md/wiki/Example-lamborghini) | Preview exterior finishes · 车身涂装预览 |
| [Renault](https://github.com/Billy775326/frontend-md/wiki/Example-renault) | Build a compatible option set · 选装组合配置 |
| [Tesla](https://github.com/Billy775326/frontend-md/wiki/Example-tesla) | Resume a vehicle configuration · 车辆配置续选 |

The first frame illustrates a fictional problem. Open any image to enlarge it. 首图是模拟反例，点击图片可放大。

## BMW · 车型配置级别对比

**Compare vehicle trims**

Trim data sits on separate pages · 配置需要跨页记忆

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![BMW · Trim data sits on separate pages](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-before.png) | ![BMW · Differences only](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-ui.png) | ![BMW · 1 difference](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-ux.png) |

**Try · 试一试**　`Differences only` → `1 difference`

Pin two trims over aligned features and switch to differences only. Preserve the chosen engine variant.

浅色目录固定两款配置，切换只看差异不重置动力选择。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-bmw) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## BMW M · 赛道圈速分析

**Explore a circuit lap**

Video has no sector markers · 视频缺少分段定位

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![BMW M · Video has no sector markers](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-before.png) | ![BMW M · Sector 2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-ui.png) | ![BMW M · 00:34 — 01:02](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-ux.png) |

**Try · 试一试**　`Sector 2` → `00:34 — 01:02`

Keep a track outline beside split times. Selecting a sector seeks the recording and marks the corresponding segment.

深色赛道图与分段时间联动，选择区段同步定位视频。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-bmw-m) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Bugatti · 工艺细节鉴赏

**Inspect craftsmanship details**

Labels compete with the finish · 常驻说明抢占外观视野

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Bugatti · Labels compete with the finish](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-before.png) | ![Bugatti · Inspect wheel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-ui.png) | ![Bugatti · Detail 01](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-ux.png) |

**Try · 试一试**　`Inspect wheel` → `Detail 01`

Offer a small numbered detail index and full-resolution inspection with a return to the same view.

黑底大图配编号索引，放大工艺细节后回到原角度和标记。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-bugatti) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Ferrari · 赛事历史浏览

**Browse racing heritage**

No direct access to a season · 连续放映缺少年份入口

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Ferrari · No direct access to a season](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-before.png) | ![Ferrari · 1984 season](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-ui.png) | ![Ferrari · Monza · 1984](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-ux.png) |

**Try · 试一试**　`1984 season` → `Monza · 1984`

Use a season index to enter a story. Keep race dates and linked vehicle notes beside each chapter.

深色影像与浅色史料交替，按赛季定位，无需播放也能读到赛事记录。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Lamborghini · 车身涂装预览

**Preview exterior finishes**

Changing perspective obscures the finish · 比较涂装时视角不一致

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Lamborghini · Changing perspective obscures the finish](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-before.png) | ![Lamborghini · Glacier blue](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-ui.png) | ![Lamborghini · Blue selected](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-ux.png) |

**Try · 试一试**　`Glacier blue` → `Blue selected`

Keep viewing angle and lighting fixed while swapping labeled finishes. Offer a text list alongside swatches.

暗色展台切换涂装时固定光照与视角，色板旁保留名称。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-lamborghini) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Renault · 选装组合配置

**Build a compatible option set**

Option replacement has no warning · 套件替换没有冲突提示

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Renault · Option replacement has no warning](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-before.png) | ![Renault · Choose touring](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-ui.png) | ![Renault · Replace sport wheels?](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-ux.png) |

**Try · 试一试**　`Choose touring` → `Replace sport wheels?`

Show dependencies next to each package and preview any displaced options before accepting a change.

黄色标记已选套件，冲突先预览替换范围，取消后保留原组合。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-renault) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Tesla · 车辆配置续选

**Resume a vehicle configuration**

Corrections require restarting · 修改配置需要重新开始

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Tesla · Corrections require restarting](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-before.png) | ![Tesla · Edit finish](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-ui.png) | ![Tesla · Finish options](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-ux.png) |

**Try · 试一试**　`Edit finish` → `Finish options`

Anchor a compact summary beside the next step. Provide direct links back to earlier choices without restarting.

全屏展台固定简短摘要，回到首步修改后保留兼容的后续选择。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-tesla) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
