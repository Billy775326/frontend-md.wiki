[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Pinterest · 灵感素材收藏

**Collect visual references**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/pinterest/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L909) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L128)

## DESIGN.md

**Visual reference · 视觉参考**　A masonry grid lets images vary in height while red marks the save decision.

The main task comes first. **Board notes** follows below. 主任务在上，相关资料在页面下方。

[![Pinterest · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/pinterest/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L157)

**UX.md**　`Preview Travel board` → `No Harbor pin`　·　Undo / 返回　`Close board`

Inspect the Travel board without unmounting the gallery. Update membership immediately as the Harbor image is saved or removed. 在瀑布流原位预览旅行收藏夹，保存和移除港口图时同步更新。

[![Pinterest · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#pinterest`

`Save to Travel` → `Saved to Travel`

Reset the UX version before trying the second image. **UX.md**　`Preview Travel board` → `No Harbor pin`　·　Undo / 返回　`Close board`

切换到第二版并重置，再按上面的操作复现右图。打开 **Board notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep a visible Save action with a board chooser. Restore the same item after preview even when nearby images load.

瀑布流保留可聚焦收藏入口，预览返回按图片标识恢复位置。

**Trade-off · 取舍**　Hover-only actions disappear for touch and keyboard users.

**Check in your project · 项目验收**　Save by keyboard, open a tall image and return after the grid reflows. Focus follows the original item.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/pinterest.md) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[← Oura](https://github.com/Billy775326/frontend-md/wiki/Example-oura) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [PlayStation →](https://github.com/Billy775326/frontend-md/wiki/Example-playstation)
