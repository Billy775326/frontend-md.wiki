[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Pinterest · 灵感素材收藏

**Collect visual references**

**给参与者的任务**　把海港图收进旅行画板，再确认是否存对地方。撤销后它还在哪里？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A traveler collecting inspiration needs to verify that Harbor reached the intended board.

**体验目标**　瀑布流保留可聚焦收藏入口，预览返回按图片标识恢复位置。

Both images show the result of **Save to Travel**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/pinterest-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/pinterest/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L92)

[![Pinterest · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png)

**Visual reference · 视觉参考**　A masonry grid lets images vary in height while red marks the save decision.

## DESIGN.md + UX.md

Inspect the Travel board without unmounting the gallery. Update membership immediately as the Harbor image is saved or removed. 在瀑布流原位预览旅行收藏夹，保存和移除港口图时同步更新。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/pinterest-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/pinterest/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L115)

[![Pinterest · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#pinterest`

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

## Review · 设计评审

Keep a visible Save action with a board chooser. Restore the same item after preview even when nearby images load.

**Trade-off · 取舍**　Hover-only actions disappear for touch and keyboard users.

**Check in your project · 项目验收**　Save by keyboard, open a tall image and return after the grid reflows. Focus follows the original item.

**Study prompt · 用户验证**　For a bookmark manager return to the original item. Ask which collection changed and check for an accidental second save.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/pinterest.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L909) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[← Oura](https://github.com/Billy775326/frontend-md/wiki/Example-oura) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [PlayStation →](https://github.com/Billy775326/frontend-md/wiki/Example-playstation)
