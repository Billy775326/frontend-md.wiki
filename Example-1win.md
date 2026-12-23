[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# 1win · 实时赛程跟踪

**Follow a live fixture board**

深色密集赛程用文字配状态色，比分刷新后固定当前赛事与焦点。

## 1. Before · 模拟反例

Rotating scores hide the pinned game · 轮播切走正在看的比赛

![1win · Rotating scores hide the pinned game](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-before.png)

## 2. Layout · 界面设计

Dense near-black rails use heavy type with green and blue signals.

For a read-only score board, anchor the chosen match and pair live indicators with text and update time.

![1win · Refresh scores](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Refresh scores` → `Orchard 2`

![1win · Orchard 2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Automatic rail rotation moves a match away while someone is reading it.

**Check in your project · 项目验收**　Update three scores while one fixture has focus. Its position and focus stay stable.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/1win.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
