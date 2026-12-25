**Pinterest · 灵感素材收藏**

**Collect visual references**　Inspect the Travel board without unmounting the gallery. Update membership immediately as the Harbor image is saved or removed. 在瀑布流原位预览旅行收藏夹，保存和移除港口图时同步更新。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　把海港图收进旅行画板，再确认是否存对地方。撤销后它还在哪里？

<a name="example-pinterest"></a>

**Same action · 同一步操作**　`Save to Travel` → `Saved to Travel`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png" width="49%" align="top" alt="Pinterest · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png" width="49%" align="top" alt="Pinterest · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png" width="100%" align="top" alt="Pinterest · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png" width="100%" align="top" alt="Pinterest · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-pinterest)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Weekend inspiration**
>
> Organize inspiration for a weekend trip to the coast.

**Base example · 基础示例**　`Save to Travel` → `Saved to Travel`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Harbor
Undo save
Saved to Travel
Posters
Type studies
Sunset
Color ideas
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/pinterest/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/pinterest-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L92)

**Visual reference · 视觉参考**　A masonry grid lets images vary in height while red marks the save decision.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　瀑布流保留可聚焦收藏入口，预览返回按图片标识恢复位置。

**Same action · 同一步操作**　`Save to Travel` → `Saved to Travel`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Harbor
Travel
Saved
Preview Travel board
Harbor
Undo save
Saved to Travel
Posters
Type studies
Sunset
Color ideas
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/pinterest/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/pinterest-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L115)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A traveler collecting inspiration needs to verify that Harbor reached the intended board.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#pinterest`

Reset before each trial. Keep the steps within a trial together. Open **Board notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Board notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　查看旅行画板，返回保存海港图，再次查看，撤销后确认画板内容。

`Preview Travel board` → `Close board` → `Save to Travel` → `Preview Travel board` → `Undo save`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L62)

**Separate trial · 重置后另试**

**UX.md**　`Preview Travel board` → `No Harbor pin`　·　Undo / 返回　`Close board`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close board
No Harbor pin
Harbor
Save to Travel
Coastal walks
Posters
Type studies
Sunset
Color ideas
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Return to an item · 原位返回](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/return.md)　Anchor return to the focused pin after the masonry columns reflow. If the pin disappears, move to the next saved item in reading order.

瀑布流重排后按图返回，图片消失则聚焦相邻收藏。

Keep a visible Save action with a board chooser. Restore the same item after preview even when nearby images load.

**Trade-off · 取舍**　Hover-only actions disappear for touch and keyboard users.

**Check in your project · 项目验收**　Save by keyboard, open a tall image and return after the grid reflows. Focus follows the original item.

**Study prompt · 用户验证**　For a bookmark manager return to the original item. Ask which collection changed and check for an accidental second save.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Oura](https://github.com/Billy775326/frontend-md/wiki/Example-oura) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-pinterest) · [PlayStation →](https://github.com/Billy775326/frontend-md/wiki/Example-playstation)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/pinterest.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L909) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

[↑ Compare · 返回对照图](#user-content-example-pinterest)
