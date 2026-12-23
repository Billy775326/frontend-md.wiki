[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Composio · 外部工具接入

**Connect an integration**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/composio/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L365) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L49)

## DESIGN.md

**Visual reference · 视觉参考**　A concentrated electric blue accent separates deliberate actions from dark technical panels.

The main task comes first. **Access details** follows below. 主任务在上，相关资料在页面下方。

[![Composio · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/composio/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L47)

**UX.md**　`Review permission scope` → `Read requested`　·　Undo / 返回　`Hide scope`

Translate requested access into a read and write summary beside the target account. After cancellation show that neither permission was granted. 按读写分解本次授权，取消后显示未授予任何权限，防止把申请当成已连接。

[![Composio · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#composio`

`Cancel authorization` → `Disconnected`

Reset the UX version before trying the second image. **UX.md**　`Review permission scope` → `Read requested`　·　Undo / 返回　`Hide scope`

切换到第二版并重置，再按上面的操作复现右图。打开 **Access details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show the destination account and requested capabilities before connection. Keep a test action beside the confirmed account.

深色面板先列目标账号与权限，蓝色连接操作取消后保持未连接。

**Trade-off · 取舍**　An instant connect tile obscures which workspace receives access.

**Check in your project · 项目验收**　Cancel authorization, return and verify the integration is still labeled disconnected.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/composio.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← ClickHouse](https://github.com/Billy775326/frontend-md/wiki/Example-clickhouse) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Databricks →](https://github.com/Billy775326/frontend-md/wiki/Example-databricks)
