[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Docker · 容器镜像选择

**Select a container image**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Choose an image**
>
> Prepare a pull command for the target machine.

**Base example · 基础示例**　`ARM64` → `sha256:1f9d`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
sample-api · v4
AMD64
ARM64
docker pull --platform linux/arm64 \
  example/sample-api@sha256:1f9d…
Preview only · Digest abbreviated
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/docker-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/docker/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L73)

[![Docker · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png)

**Visual reference · 视觉参考**　Off-white surfaces frame contrasting dark bands and mono technical text.

## DESIGN.md + UX.md

Inspect the architecture and digest as one pull target. Flag abbreviated digests as previews so the sample cannot be mistaken for a runnable command. 架构和摘要成对核对，切换平台后更新两者，截断摘要只用于预览。

**UX.md**　`Inspect target` → `amd64 · 7c23`　·　Undo / 返回　`Close target`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
sample-api · v4
AMD64
ARM64
docker pull --platform linux/amd64 \
  example/sample-api@sha256:7c23…
Preview only · Digest abbreviated
Close target
amd64 · 7c23…
Full digest required before use.
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/docker-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/docker/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L85)

[![Docker · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#docker`

Choose a version and reset before each action. Open **Image details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Image details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pair platform and tag selectors with a command preview containing the resolved digest.

深色命令区联动平台和标签，切换架构后核对复制的摘要。

**Trade-off · 取舍**　A universal copy command hides architecture differences.

**Check in your project · 项目验收**　Switch from one architecture to another and verify the displayed and copied digest change together.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/docker.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L381) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Databricks](https://github.com/Billy775326/frontend-md/wiki/Example-databricks) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [HashiCorp →](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp)
