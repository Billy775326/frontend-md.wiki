[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Automotive · 汽车

<a name="examples"></a>

<details>
<summary>Browse 7 examples · 按任务选择示例（7）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [BMW](https://github.com/Billy775326/frontend-md/wiki/Example-bmw) | Compare vehicle trims · 车型配置级别对比 |
| [BMW M](https://github.com/Billy775326/frontend-md/wiki/Example-bmw-m) | Explore a circuit lap · 赛道圈速分析 |
| [Bugatti](https://github.com/Billy775326/frontend-md/wiki/Example-bugatti) | Inspect craftsmanship details · 工艺细节鉴赏 |
| [Ferrari](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari) | Browse racing heritage · 赛事历史浏览 |
| [Lamborghini](https://github.com/Billy775326/frontend-md/wiki/Example-lamborghini) | Preview exterior finishes · 车身涂装预览 |
| [Renault](https://github.com/Billy775326/frontend-md/wiki/Example-renault) | Build a compatible option set · 选装组合配置 |
| [Tesla](https://github.com/Billy775326/frontend-md/wiki/Example-tesla) | Resume a vehicle configuration · 车辆配置续选 |

</details>

Keep the vehicle or event identifiable as the viewer changes angle, specification or time. Surface conflicts before replacing selections.

切换视角、配置和时间时保留车辆或赛事身份，替换前先解释冲突。

Both pages use the same visual reference and fictional records. The second image shows the result of the named action. Select an image for its full size.

左图为基础页面，右图展示触发专属交互后的状态。点图查看原图，进入 UX.md 查阅设计依据、异常处理和验收条件。

## BMW · 车型配置级别对比

**Compare vehicle trims**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bmw/UX.md)

浅色目录固定两款配置，切换只看差异不重置动力选择。

Give wheel sizes a shared unit switch above the comparison. Preserve the powertrain and both trims across filtering.

**Base example · 基础示例**　`Differences only` → `1 difference`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-design.png)

**UX.md**　`Use millimetres` → `457.2 mm`　·　Undo / 返回　`Use inches`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![BMW · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design.png) | [![BMW · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Differences only</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Vehicle guide**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-bmw) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L1) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## BMW M · 赛道圈速分析

**Explore a circuit lap**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bmw-m/UX.md)

深色赛道图与分段时间联动，选择区段同步定位视频。

Scrub between sectors using the numbered controls. Put elapsed time beside the selected interval so a driver need not subtract timestamps.

**Base example · 基础示例**　`Sector 2` → `00:34 — 01:02`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-m-design.png)

**UX.md**　`Show splits` → `34 seconds`　·　Undo / 返回　`Hide splits`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-m-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![BMW M · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design.png) | [![BMW M · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-m-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Sector 2</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Session**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L15)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-bmw-m) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L14) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Bugatti · 工艺细节鉴赏

**Inspect craftsmanship details**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bugatti/UX.md)

黑底大图配编号索引，放大工艺细节后回到原角度和标记。

Expose a numbered inspection key outside the photograph. Retain the camera number when moving between the silhouette and wheel.

**Base example · 基础示例**　`Inspect wheel` → `Detail 01`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bugatti-design.png)

**UX.md**　`Show inspection key` → `01 · Front alloy`　·　Undo / 返回　`Hide key`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bugatti-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Bugatti · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design.png) | [![Bugatti · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Inspect wheel</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Design notes**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L34)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-bugatti) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L26) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Ferrari · 赛事历史浏览

**Browse racing heritage**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/ferrari/UX.md)

深色影像与浅色史料交替，按赛季定位，无需播放也能读到赛事记录。

Let readers replace film with a chronological text index. Follow the selected season without starting playback.

**Base example · 基础示例**　`1984 season` → `Monza · 1984`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ferrari-design.png)

**UX.md**　`Text archive` → `Season index`　·　Undo / 返回　`Show film still`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ferrari-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Ferrari · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-design.png) | [![Ferrari · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ferrari-design-ux.png) |

<details>
<summary>Try both pages · 试一试　1984 season</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Archive notes**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L50)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L36) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Lamborghini · 车身涂装预览

**Preview exterior finishes**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/lamborghini/UX.md)

暗色展台切换涂装时固定光照与视角，色板旁保留名称。

Put both finishes under the same studio light for comparison. Leave the selection and camera independent of comparison mode.

**Base example · 基础示例**　`Glacier blue` → `Blue selected`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lamborghini-design.png)

**UX.md**　`Compare paints` → `Fixed lighting`　·　Undo / 返回　`Single car`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lamborghini-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Lamborghini · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png) | [![Lamborghini · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Glacier blue</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Finish guide**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L74)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-lamborghini) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L48) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Renault · 选装组合配置

**Build a compatible option set**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/renault/UX.md)

黄色标记已选套件，冲突先预览替换范围，取消后保留原组合。

Show the conflicting wheel sets before the replacement prompt. Mark the installed set explicitly and let cancellation preserve it.

**Base example · 基础示例**　`Choose touring` → `Replace sport wheels?`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/renault-design.png)

**UX.md**　`Compare wheel sets` → `Sport · Installed`　·　Undo / 返回　`Hide comparison`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/renault-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Renault · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design.png) | [![Renault · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Choose touring</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Package details**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L92)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-renault) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L56) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Tesla · 车辆配置续选

**Resume a vehicle configuration**　·　[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/tesla/UX.md)

全屏展台固定简短摘要，回到首步修改后保留兼容的后续选择。

Keep a compact build receipt within reach of the paint step. Refresh only the changed finish on confirmation and retain seating and range.

**Base example · 基础示例**　`Edit finish` → `Finish options`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tesla-design.png)

**UX.md**　`Review selections` → `Cabin · Five seats`　·　Undo / 返回　`Close receipt`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tesla-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Tesla · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png) | [![Tesla · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Edit finish</summary>

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Configuration**，按 Esc 返回，核对操作结果是否保留。

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L115)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-tesla) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L69) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
