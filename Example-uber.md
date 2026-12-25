**Uber · 上车点确认**

**Confirm a pickup point**　Offer a textual pickup card keyed to the active gate. Recompute the landmark and direction on entrance change before sharing. 按当前入口生成可读上车说明，切换后同步更新方向、站点和地标。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　不依赖地图颜色，为东门接车写一句能找到乘客的说明。换回西门后还能照用吗？

<a name="example-uber"></a>

**Same action · 同一步操作**　`East entrance` → `Gate E`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png" width="49%" align="top" alt="Uber · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png" width="49%" align="top" alt="Uber · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png" width="100%" align="top" alt="Uber · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png" width="100%" align="top" alt="Uber · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-uber)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Confirm pickup**
>
> Find a meeting point at the correct entrance to the station.

**Base example · 基础示例**　`East entrance` → `Gate E`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Gate E
44 Market Street
Central Station
West entrance
East entrance
Gate E · Taxi lane
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/uber/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/uber-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L175)

**Visual reference · 视觉参考**　A black-and-white structure gives location text high priority beside a map.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　黑白地址栏联动地图与入口，文字选择也能更换上车点。

**Same action · 同一步操作**　`East entrance` → `Gate E`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Station
Central
Gate
E
Meeting point
Taxi lane
Gate E
44 Market Street
Central Station
West entrance
East entrance
Gate E · Taxi lane
Preview pickup note
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/uber/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/uber-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L211)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A rider at a station needs a pickup gate identifiable from words as well as the map.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#uber`

Reset before each trial. Keep the steps within a trial together. Open **Location details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Location details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切到东门，预览接车说明，再切到西门确认路标和地址。

`East entrance` → `Preview pickup note` → `West entrance`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L132)

**Separate trial · 重置后另试**

**UX.md**　`Preview pickup note` → `West · Bus stop`　·　Undo / 返回　`Return to map`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Return to map
Central Station · 44 Market Street
West entrance
East entrance
Gate A · West · Bus stop
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Canvas tools · 画布工具](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/canvas.md)　Let the address field select an entrance without dragging the map. If several doors share an address, request a named entrance before confirmation.

地址可替代拖图，同址多门再核对入口。

Keep the pickup label and address visible while the pin moves. Provide a searchable text alternative to dragging.

**Trade-off · 取舍**　A pin alone cannot distinguish nearby entrances with the same street address.

**Check in your project · 项目验收**　Select a different entrance by text and verify both marker and summary update before confirmation.

**Study prompt · 用户验证**　For venue access provide text landmarks even without a map. Ask the rider to state the gate and meeting point.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Threads](https://github.com/Billy775326/frontend-md/wiki/Example-threads) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-uber) · [Vodafone →](https://github.com/Billy775326/frontend-md/wiki/Example-vodafone)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/uber.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L965) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

[↑ Compare · 返回对照图](#user-content-example-uber)
