**Bugatti · 工艺细节鉴赏**

**Inspect craftsmanship details**　Expose a numbered inspection key outside the photograph. Retain the camera number when moving between the silhouette and wheel. 在照片外按编号定位工艺细节，进出轮毂特写保留相机角度。

[Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　放大前轮花纹，再回到侧面。哪一个视角和标记能把你带回同一处细节？

<a name="example-bugatti"></a>

**Same action · 同一步操作**　`Inspect wheel` → `Detail 01`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design.png" width="49%" align="top" alt="Bugatti · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design-ux.png" width="49%" align="top" alt="Bugatti · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design.png" width="100%" align="top" alt="Bugatti · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bugatti-design-ux.png" width="100%" align="top" alt="Bugatti · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-bugatti)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Exterior details**
>
> Explore a side profile and its wheel design under studio lighting.

**Base example · 基础示例**　`Inspect wheel` → `Detail 01`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Detail 01
Return to side profile
Alloy pattern · Front wheel
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/bugatti/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bugatti-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L26)

**Visual reference · 视觉参考**　Widely spaced uppercase text and restrained black framing reserve space for vehicle photographs.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　黑底大图配编号索引，放大工艺细节后回到原角度和标记。

**Same action · 同一步操作**　`Inspect wheel` → `Detail 01`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Camera 2
Front wheel
Alloy detail
Detail 01
Return to side profile
Alloy pattern · Front wheel
Show inspection key
Camera 2
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bugatti/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bugatti-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L34)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A collector inspecting an alloy detail wants to return to the same side view and marker.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bugatti`

Reset before each trial. Keep the steps within a trial together. Open **Design notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Design notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　显示部件索引，检查前轮花纹，回侧视图核对相机编号。

`Show inspection key` → `Inspect wheel` → `Return to side profile`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/automotive.js#L19)

**Separate trial · 重置后另试**

**UX.md**　`Show inspection key` → `01 · Front alloy`　·　Undo / 返回　`Hide key`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Side profile
Inspect wheel
Camera 2 · Driver side
Hide key
Camera 2
01 · Front alloy
Driver side · Front wheel
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Canvas tools · 画布工具](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/canvas.md)　Use the numbered detail index as a second way into the black stage. A different camera angle invalidates a hotspot unless it has a mapped counterpart.

细节可按编号进入，切视角后只沿用有对应点的标记。

Offer a small numbered detail index and full-resolution inspection with a return to the same view.

**Trade-off · 取舍**　Permanent text overlays compete with surface finishes.

**Check in your project · 项目验收**　Open a detail, zoom and close. The original exterior angle and selected marker return.

**Study prompt · 用户验证**　In a museum viewer keep the object angle with the annotation. Ask which wheel was enlarged without reopening the detail.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← BMW M](https://github.com/Billy775326/frontend-md/wiki/Example-bmw-m) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#user-content-example-bugatti) · [Ferrari →](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/bugatti.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1029) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-bugatti)
