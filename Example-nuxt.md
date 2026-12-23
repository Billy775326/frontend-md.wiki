[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Nuxt · 框架模块选择

**Choose a framework module**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nuxt/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L253) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L89)

## DESIGN.md

**Visual reference · 视觉参考**　Mint accents and fine outlines separate code windows from a dark module catalogue.

The main task comes first. **Project setup** follows below. 主任务在上，相关资料在页面下方。

[![Nuxt · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/nuxt/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L116)

**UX.md**　`Prepare compatible install` → `image-tools legacy-charts`　·　Undo / 返回　`Close install list`

Build a single install list from compatible modules. Switching to version 4 must remove the legacy chart from the command and explain why. 按当前框架版本组合可执行命令，切到 4 时移除旧图表模块并保留原因。

[![Nuxt · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nuxt`

`Nuxt 4` → `Needs version 3`

Reset the UX version before trying the second image. **UX.md**　`Prepare compatible install` → `image-tools legacy-charts`　·　Undo / 返回　`Close install list`

切换到第二版并重置，再按上面的操作复现右图。打开 **Project setup**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Expose version compatibility and maintenance status on each result. Put setup commands in the selected module panel.

暗色模块目录先显示兼容性，改变框架版本后解释不可用项并更新安装命令。

**Trade-off · 取舍**　A logo wall alone makes unsupported modules appear interchangeable.

**Check in your project · 项目验收**　Change the framework version. Incompatible choices lose their install action and explain why.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/nuxt.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Lovable](https://github.com/Billy775326/frontend-md/wiki/Example-lovable) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Raycast →](https://github.com/Billy775326/frontend-md/wiki/Example-raycast)
