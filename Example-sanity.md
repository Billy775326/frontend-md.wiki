**Sanity · 内容发布前预览**

**Preview editorial changes**　Expose request order alongside the preview revision. When a stale response arrives, record the discard and retain the newer article. 用请求记录核对返回顺序，迟到的旧预览标记为已丢弃，正文仍绑定新修订。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　早先的预览比新预览更晚返回。编辑现在应审阅哪一版，依据是什么？

<a name="example-sanity"></a>

**Same action · 同一步操作**　`Receive late preview` → `Older response ignored`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png" width="49%" align="top" alt="Sanity · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png" width="49%" align="top" alt="Sanity · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design.png" width="100%" align="top" alt="Sanity · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sanity-design-ux.png" width="100%" align="top" alt="Sanity · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-sanity)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Editorial preview**
>
> Preview a city guide while earlier revisions finish loading.

**Base example · 基础示例**　`Receive late preview` → `Older response ignored`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Draft 18
A guide to Seoul
Replay
Seoul
Preview 18
Older response ignored · v17
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sanity/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sanity-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L175)

**Visual reference · 视觉参考**　A structured near-black working surface leaves room for visually independent content.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色面板标注预览修订，迟到响应不得覆盖新内容。

**Same action · 同一步操作**　`Receive late preview` → `Older response ignored`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Visible
v18
Discarded
v17
Reason
Older revision
Draft 18
A guide to Seoul
Replay
Seoul
Preview 18
Older response ignored · v17
Trace requests
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/sanity/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sanity-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L232)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An editor waiting for two previews needs to know which revision is safe to review.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sanity`

Reset before each trial. Keep the steps within a trial together. Open **Document** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Document**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　模拟旧预览迟到，查看请求记录，重放并确认新版标题不回退。

`Receive late preview` → `Trace requests` → `Replay`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L135)

**Separate trial · 重置后另试**

**UX.md**　`Trace requests` → `v18 → displayed`　·　Undo / 返回　`Close trace`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Draft 18
A guide to Seoul
Receive late preview
Seoul
Preview 18
Waiting for earlier request
Close trace
v18 → displayed
v17 → pending
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Selection and detail · 选中与详情](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/inspector.md)　Keep the revision badge on the preview side of the dark editor. If the preview lags, retain its own revision until the new render arrives.

预览标明实际渲染版本，迟到响应不能冒充新稿。

Pair editable fields with a preview. Mark the revision rendered in the preview and indicate pending changes.

**Trade-off · 取舍**　An unlabeled live preview can make unsaved edits appear published.

**Check in your project · 项目验收**　Delay preview rendering and type twice. An older response cannot replace the newest revision.

**Study prompt · 用户验证**　In collaborative editing compare version tokens before paint. Ask for the version shown after the final network response.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Prisma](https://github.com/Billy775326/frontend-md/wiki/Example-prisma) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-sanity) · [Sentry →](https://github.com/Billy775326/frontend-md/wiki/Example-sentry)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/sanity.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L453) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-sanity)
