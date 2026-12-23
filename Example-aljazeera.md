[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Al Jazeera · 突发事件跟进

**Follow a developing story**

橙色栏目条标出直播更新，阅读旧消息时先提示条数，主动加载后再插入。

## 1. Before · 模拟反例

Updates displace the reading position · 新消息挤走正在阅读的段落

![Al Jazeera · Updates displace the reading position](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-before.png)

## 2. Layout · 界面设计

Dense Roboto headlines sit on white with a single orange section marker.

Separate verified updates by timestamp. Offer a new-updates control above the current reading position.

![Al Jazeera · Show 3 updates](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Show 3 updates` → `10:45`

![Al Jazeera · 10:45](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/aljazeera-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Prepending live paragraphs automatically can displace the reader mid-sentence.

**Check in your project · 项目验收**　Receive three updates while reading an older entry. They appear above it only on request.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/aljazeera.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
