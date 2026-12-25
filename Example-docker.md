**Docker · 容器镜像选择**

**Select a container image**　Inspect the architecture and digest as one pull target. Flag abbreviated digests as previews so the sample cannot be mistaken for a runnable command. 架构和摘要成对核对，切换平台后更新两者，截断摘要只用于预览。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　换到 ARM 设备后要重新准备镜像。你怎样确认当前命令和摘要对应这台设备？

<a name="example-docker"></a>

**Same action · 同一步操作**　`ARM64` → `sha256:1f9d`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png" width="49%" align="top" alt="Docker · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png" width="49%" align="top" alt="Docker · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design.png" width="100%" align="top" alt="Docker · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-design-ux.png" width="100%" align="top" alt="Docker · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-docker)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/docker/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/docker-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L73)

**Visual reference · 视觉参考**　Off-white surfaces frame contrasting dark bands and mono technical text.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色命令区联动平台和标签，切换架构后核对复制的摘要。

**Same action · 同一步操作**　`ARM64` → `sha256:1f9d`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Platform
linux/arm64
Tag
v4
Digest prefix
1f9d
sample-api · v4
AMD64
ARM64
docker pull --platform linux/arm64 \
  example/sample-api@sha256:1f9d…
Preview only · Digest abbreviated
Inspect target
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/docker/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/docker-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L85)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A developer pulling a sample image for an ARM laptop needs its matching immutable digest.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#docker`

Reset before each trial. Keep the steps within a trial together. Open **Image details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Image details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先核对目标架构，切到 ARM64，再回 AMD64，检查摘要和命令始终对应。

`Inspect target` → `ARM64` → `AMD64`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L49)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Switching views · 同级视图切换](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/tabs.md)　Let platform and tag own one dark copy block. A digest pinned to another architecture must disappear while its replacement resolves.

架构或标签变化时先撤下旧摘要再换命令。

Pair platform and tag selectors with a command preview containing the resolved digest.

**Trade-off · 取舍**　A universal copy command hides architecture differences.

**Check in your project · 项目验收**　Switch from one architecture to another and verify the displayed and copied digest change together.

**Study prompt · 用户验证**　For binary downloads include the OS ABI. Compare the copied digest to the selected platform and count stale commands.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Databricks](https://github.com/Billy775326/frontend-md/wiki/Example-databricks) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-docker) · [HashiCorp →](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/docker.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L381) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

[↑ Compare · 返回对照图](#user-content-example-docker)
