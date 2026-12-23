[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Expo · 测试构建分发

**Distribute a test build**

白底按平台分组，扫码和链接共用当前版本与渠道，切换后同步更新。

## 1. Before · 模拟反例

No build or platform identity · 安装入口缺少平台和版本

![Expo · No build or platform identity](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-before.png)

## 2. Layout · 界面设计

Sky-blue gradients introduce a white surface with distinct ecosystem tiles.

Group builds by platform, with version and channel beside each install target. Offer a text link alongside any scan code.

![Expo · Android](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Android` → `Build A-28`

![Expo · Build A-28](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　One global install link hides platform differences.

**Check in your project · 项目验收**　Switch platform and confirm both the code and link resolve to the newly labeled build.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/expo.md) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
