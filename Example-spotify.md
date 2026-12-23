[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Spotify · 播放队列排序

**Reorder a playback queue**

深色队列固定当前播放栏，调整下一首不打断播放进度。

## 1. Before · 模拟反例

Current track mixed with upcoming items · 播放中的曲目混在待播列表里

![Spotify · Current track mixed with upcoming items](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-before.png)

## 2. Layout · 界面设计

Album artwork supplies color within layered near-black surfaces.

Keep the current track and transport fixed while reordering upcoming tracks. Offer keyboard move actions.

![Spotify · Move Echo to next](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Move Echo to next` → `Next · Echo`

![Spotify · Next · Echo](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/spotify-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Moving the active player together with the list can interrupt control of playback.

**Check in your project · 项目验收**　Move the last item to next and verify the current track and playhead continue unchanged.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/spotify.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
