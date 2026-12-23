[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Threads · 社交回复链阅读

**Read a reply chain**

细线分隔回复，保留父帖，展开上方分支不改变当前阅读锚点。

## 1. Before · 模拟反例

Replies lack their parent · 回复被平铺，缺少父帖关系

![Threads · Replies lack their parent](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-before.png)

## 2. Layout · 界面设计

System typography and hairline divisions make the post the dominant element.

Show the parent above a focused reply chain. Expand intervening replies on demand and preserve the reading anchor.

![Threads · Show earlier replies](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Show earlier replies` → `Nora replied`

![Threads · Nora replied](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Flattening all replies obscures who answered whom.

**Check in your project · 项目验收**　Expand a hidden branch above the current reply and verify the same parent and reply remain identifiable.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/threads.md) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
