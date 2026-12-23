[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Uber · 上车点确认

**Confirm a pickup point**

黑白地址栏联动地图与入口，文字选择也能更换上车点。

## 1. Before · 模拟反例

A map pin hides the entrance · 地图定位看不出具体入口

![Uber · A map pin hides the entrance](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-before.png)

## 2. Layout · 界面设计

A black-and-white structure gives location text high priority beside a map.

Keep the pickup label and address visible while the pin moves. Provide a searchable text alternative to dragging.

![Uber · East entrance](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`East entrance` → `Gate E`

![Uber · Gate E](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A pin alone cannot distinguish nearby entrances with the same street address.

**Check in your project · 项目验收**　Select a different entrance by text and verify both marker and summary update before confirmation.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/uber.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
