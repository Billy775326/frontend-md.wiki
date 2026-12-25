**DJI · 摄影设备选型**

**Match a camera to a shot**　Keep the frame and its capture settings together. Use a contact sheet to compare focal lengths without losing which camera took each shot. 对照样片时把机身和镜头参数固定在各自照片下，当前场景单独标记。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　同事想重拍海岸那一帧。告诉他对应的设备和镜头参数，避免拿到山顶照片的设置。

<a name="example-dji"></a>

**Same action · 同一步操作**　`Coast` → `24 mm`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png" width="49%" align="top" alt="DJI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png" width="49%" align="top" alt="DJI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png" width="100%" align="top" alt="DJI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png" width="100%" align="top" alt="DJI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-dji)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Through the lens**
>
> Review sample compositions from the same camera in two locations.

**Base example · 基础示例**　`Coast` → `24 mm`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Summit
Coast
Atlantic coast
Air 2
24 mm · f/4 · ISO 100
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/dji/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dji-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L26)

**Visual reference · 视觉参考**　Square photographic tiles with clear gutters separate hardware families while rounded actions invite inspection.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　方形样片紧邻拍摄参数，切换场景后设备与镜头同步变化。

**Same action · 同一步操作**　`Coast` → `24 mm`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Air 2
Coast
Lens
24 mm
Exposure
f/4 · ISO 100
Summit
Coast
Atlantic coast
Air 2
24 mm · f/4 · ISO 100
Compare shots
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/dji/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dji-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L29)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A videographer choosing a coastal shot needs the lens details that belong to that frame.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#dji`

Reset before each trial. Keep the steps within a trial together. Open **Shoot notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Shoot notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切到海岸画面，对照两台设备，回到山顶检查镜头和曝光值。

`Coast` → `Compare shots` → `Summit`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L19)

**Separate trial · 重置后另试**

**UX.md**　`Compare shots` → `Coast · Air 2`　·　Undo / 返回　`Single frame`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Single frame
Summit
Coast
Summit · Studio 3
70 mm · f/2.8 · ISO 400
Coast · Air 2
24 mm · f/4 · ISO 100
Current · Summit
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Canvas tools · 画布工具](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/canvas.md)　Bind capture settings to the selected square sample. A composite assembled from several cameras needs per-shot metadata.

样片与参数成对切换，多机拼接按镜头标注。

Pair a sample shot with its capture settings and link to the matching hardware configuration.

**Trade-off · 取舍**　A gallery without settings makes visually similar examples hard to reproduce.

**Check in your project · 项目验收**　Switch sample scenes and verify the device, lens and settings follow the selected image.

**Study prompt · 用户验证**　For stock imagery bind metadata to the actual asset. Ask for the camera and focal length together.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Apple](https://github.com/Billy775326/frontend-md/wiki/Example-apple) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-dji) · [Ghost →](https://github.com/Billy775326/frontend-md/wiki/Example-ghost)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/dji.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L861) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-dji)
