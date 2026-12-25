**Netlify · 站点预览验收**

**Review a site preview**　Record review notes against build 41. A newer build may announce readiness but must never inherit a draft for the older preview. 验收意见绑定固定的构建 41，新构建就绪时不迁移草稿。

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　正在给预览提意见时新构建完成了。你刚写的批注会交给哪一版？

<a name="example-netlify"></a>

**Same action · 同一步操作**　`Finish newer build` → `Build 42 ready`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png" width="49%" align="top" alt="Netlify · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png" width="49%" align="top" alt="Netlify · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png" width="100%" align="top" alt="Netlify · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png" width="100%" align="top" alt="Netlify · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-netlify)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Site previews**
>
> Review a saved edition while a new build completes.

**Base example · 基础示例**　`Finish newer build` → `Build 42 ready`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Edition 41
Pinned · Build 41
Field notes
Build 42 ready · Your preview stays on 41.
Replay build
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/netlify/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/netlify-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L120)

**Visual reference · 视觉参考**　Large rounded white stages frame content, with cyan reserved for the strongest action.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白色预览区固定构建版本，出现新构建也不替换正在验收的页面。

**Same action · 同一步操作**　`Finish newer build` → `Build 42 ready`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Review target
#41
Latest available
#42
Edition 41
Pinned · Build 41
Field notes
Build 42 ready · Your preview stays on 41.
Replay build
Annotate build 41
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/netlify/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/netlify-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L148)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A reviewer writing feedback must keep the preview attached to the build originally inspected.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#netlify`

Reset before each trial. Keep the steps within a trial together. Open **Build context** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build context**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先在 41 上写批注，再让 42 完成，确认原预览和批注归属后重放。

`Annotate build 41` → `Finish newer build` → `Replay build`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/infrastructure.js#L90)

**Separate trial · 重置后另试**

**UX.md**　`Annotate build 41` → `Review for #41`　·　Undo / 返回　`Hide review note`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Edition 41
Pinned · Build 41
Field notes
Finish newer build
Hide review note
Review for #41 ·
Local draft · Edition 41
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Keep the build identifier beside the white preview. A newer build can offer a switch, but its review must start with its own evidence.

预览锁定构建，新版本可切换且须独立验收。

Show a preview and its build status together. Open the selected preview in a separate tab with its version visible.

**Trade-off · 取舍**　A global latest link can replace the build under review.

**Check in your project · 项目验收**　Finish a newer build while reviewing an older one. The active preview remains pinned.

**Study prompt · 用户验证**　For document proofs pin comments to the reviewed revision. Ask which version the editor will receive them on.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← MongoDB](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#user-content-example-netlify) · [Oracle →](https://github.com/Billy775326/frontend-md/wiki/Example-oracle)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/netlify.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L413) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-netlify)
