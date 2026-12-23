[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Netlify · 站点预览验收

**Review a site preview**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/netlify/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L413) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L120)

## DESIGN.md

**Visual reference · 视觉参考**　Large rounded white stages frame content, with cyan reserved for the strongest action.

The main task comes first. **Build context** follows below. 主任务在上，相关资料在页面下方。

[![Netlify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png)

## DESIGN.md + UX.md

Keep the working surface visible while inspecting a setting. Zoom in or collapse the inspector for more space. 在工作区旁核对设置，可放大画布或收起检查器，保留编辑状态。

[![Netlify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#netlify`

`Finish newer build` → `Build 42 ready`

Open **Build context** and press Esc to return. In the UX version, inspect **Source** alongside your work. Try **Focus** to hide the panel.

打开 **Build context**，按 Esc 返回。切到第二版，可在工作区旁核对 **Source**，再点 **Focus** 收起资料区。

## Review · 设计评审

Show a preview and its build status together. Open the selected preview in a separate tab with its version visible.

白色预览区固定构建版本，出现新构建也不替换正在验收的页面。

**Trade-off · 取舍**　A global latest link can replace the build under review.

**Check in your project · 项目验收**　Finish a newer build while reviewing an older one. The active preview remains pinned.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/netlify.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← MongoDB](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Oracle →](https://github.com/Billy775326/frontend-md/wiki/Example-oracle)
