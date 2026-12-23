[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Expo · 测试构建分发

**Distribute a test build**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/expo/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L213) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L22)

## DESIGN.md

**Visual reference · 视觉参考**　Sky-blue gradients introduce a white surface with distinct ecosystem tiles.

The main task comes first. **Release notes** follows below. 主任务在上，相关资料在页面下方。

[![Expo · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/expo/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L35)

**UX.md**　`Prepare tester note` → `Internal · iOS`　·　Undo / 返回　`Discard note`

Derive a tester handoff from the active build. Always include platform and channel with the link to prevent cross-device mixups. 按平台生成测试交接信息，切换系统时同时更新构建号和下载地址。

[![Expo · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#expo`

`Android` → `Build A-28`

Reset the UX version before trying the second image. **UX.md**　`Prepare tester note` → `Internal · iOS`　·　Undo / 返回　`Discard note`

切换到第二版并重置，再按上面的操作复现右图。打开 **Release notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Group builds by platform, with version and channel beside each install target. Offer a text link alongside any scan code.

白底按平台分组，扫码和链接共用当前版本与渠道，切换后同步更新。

**Trade-off · 取舍**　One global install link hides platform differences.

**Check in your project · 项目验收**　Switch platform and confirm both the code and link resolve to the newly labeled build.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/expo.md) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

---

[← Cursor](https://github.com/Billy775326/frontend-md/wiki/Example-cursor) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [GitHub →](https://github.com/Billy775326/frontend-md/wiki/Example-github)
