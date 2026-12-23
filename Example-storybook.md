[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Storybook · 组件状态审阅

**Inspect component states**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/storybook/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L285) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L140)

## DESIGN.md

**Visual reference · 视觉参考**　The dark introduction gives way to a bright catalog with thin separators and documentation navigation.

The main task comes first. **Component notes** follows below. 主任务在上，相关资料在页面下方。

[![Storybook · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/storybook/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L186)

**UX.md**　`Use 640 px canvas` → `w=640`　·　Undo / 返回　`Use 360 px canvas`

Change the canvas width independently of upload state. Encode both in the share query, including when reproducing the error. 画布宽度独立于上传状态，切换变体后分享链接同时携带状态和宽度。

[![Storybook · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#storybook`

`Error variant` → `Retry upload`

Reset the UX version before trying the second image. **UX.md**　`Use 640 px canvas` → `w=640`　·　Undo / 返回　`Use 360 px canvas`

切换到第二版并重置，再按上面的操作复现右图。打开 **Component notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the story tree beside an isolated canvas. Encode the selected variant and viewport in its shareable link.

浅色目录与独立画布并排，分享链接保留组件变体和视口。

**Trade-off · 取舍**　A gallery of static thumbnails cannot expose focus and error transitions.

**Check in your project · 项目验收**　Open a copied link in a fresh window and verify the same variant, width and interactive state.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/storybook.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Retool](https://github.com/Billy775326/frontend-md/wiki/Example-retool) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Superhuman →](https://github.com/Billy775326/frontend-md/wiki/Example-superhuman)
