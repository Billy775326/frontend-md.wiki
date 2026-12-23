[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Pinterest · 灵感素材收藏

**Collect visual references**

瀑布流保留可聚焦收藏入口，预览返回按图片标识恢复位置。

## 1. Before · 模拟反例

Hover is the only save path · 收藏只能依靠悬停

![Pinterest · Hover is the only save path](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-before.png)

## 2. Layout · 界面设计

A masonry grid lets images vary in height while red marks the save decision.

Keep a visible Save action with a board chooser. Restore the same item after preview even when nearby images load.

![Pinterest · Save to Travel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Save to Travel` → `Saved to Travel`

![Pinterest · Saved to Travel](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/pinterest-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Hover-only actions disappear for touch and keyboard users.

**Check in your project · 项目验收**　Save by keyboard, open a tall image and return after the grid reflows. Focus follows the original item.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/pinterest.md) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
