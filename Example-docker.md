[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Docker · 容器镜像选择

**Select a container image**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/docker/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L381) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L73)

## DESIGN.md

**Visual reference · 视觉参考**　Off-white surfaces frame contrasting dark bands and mono technical text.

The main task comes first. **Image details** follows below. 主任务在上，相关资料在页面下方。

[![Docker · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/docker/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L85)

**UX.md**　`Inspect target` → `amd64 · 7c23`　·　Undo / 返回　`Close target`

Inspect the architecture and digest as one pull target. Flag abbreviated digests as previews so the sample cannot be mistaken for a runnable command. 架构和摘要成对核对，切换平台后更新两者，截断摘要只用于预览。

[![Docker · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#docker`

`ARM64` → `sha256:1f9d`

Reset the UX version before trying the second image. **UX.md**　`Inspect target` → `amd64 · 7c23`　·　Undo / 返回　`Close target`

切换到第二版并重置，再按上面的操作复现右图。打开 **Image details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pair platform and tag selectors with a command preview containing the resolved digest.

深色命令区联动平台和标签，切换架构后核对复制的摘要。

**Trade-off · 取舍**　A universal copy command hides architecture differences.

**Check in your project · 项目验收**　Switch from one architecture to another and verify the displayed and copied digest change together.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/docker.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Databricks](https://github.com/Billy775326/frontend-md/wiki/Example-databricks) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [HashiCorp →](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp)
