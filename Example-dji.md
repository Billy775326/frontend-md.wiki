[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# DJI · 摄影设备选型

**Match a camera to a shot**

**给参与者的任务**　同事想重拍海岸那一帧。告诉他对应的设备和镜头参数，避免拿到山顶照片的设置。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A videographer choosing a coastal shot needs the lens details that belong to that frame.

**体验目标**　方形样片紧邻拍摄参数，切换场景后设备与镜头同步变化。

Both images show the result of **Coast**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dji-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/dji/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L26)

[![DJI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design.png)

**Visual reference · 视觉参考**　Square photographic tiles with clear gutters separate hardware families while rounded actions invite inspection.

## DESIGN.md + UX.md

Keep the frame and its capture settings together. Use a contact sheet to compare focal lengths without losing which camera took each shot. 对照样片时把机身和镜头参数固定在各自照片下，当前场景单独标记。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dji-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/dji/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L29)

[![DJI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dji-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#dji`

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

## Review · 设计评审

Pair a sample shot with its capture settings and link to the matching hardware configuration.

**Trade-off · 取舍**　A gallery without settings makes visually similar examples hard to reproduce.

**Check in your project · 项目验收**　Switch sample scenes and verify the device, lens and settings follow the selected image.

**Study prompt · 用户验证**　For stock imagery bind metadata to the actual asset. Ask for the camera and focal length together.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/dji.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L861) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Apple](https://github.com/Billy775326/frontend-md/wiki/Example-apple) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Ghost →](https://github.com/Billy775326/frontend-md/wiki/Example-ghost)
