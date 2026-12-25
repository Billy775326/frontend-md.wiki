**monday.com · 工作状态快速更新**

**Update work status inline**　Rehearse a failed status save only on Preview. Restore that cell and keep the other owner and status untouched, then allow retry. 模拟单行保存失败，恢复原状态并保留重试，另一行无需回滚。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　把预览任务标成就绪，但这次保存没成功。谁需要重试，文案任务有变化吗？

<a name="example-monday"></a>

**Same action · 同一步操作**　`Mark ready` → `Preview · Ready`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png" width="49%" align="top" alt="monday.com · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png" width="49%" align="top" alt="monday.com · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png" width="100%" align="top" alt="monday.com · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png" width="100%" align="top" alt="monday.com · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-monday)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Release board**
>
> Prepare the preview for handoff and track the remaining copy review.

**Base example · 基础示例**　`Mark ready` → `Preview · Ready`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Task | Owner | Status
Preview | Anya | Ready ✓
Copy | Sam | In review
Preview · Ready
Undo update
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/monday/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/monday-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L106)

**Visual reference · 视觉参考**　Multiple status colors coexist with a distinct indigo action accent.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　多色状态格直接切换并显示文字，保存失败只还原对应行。

**Same action · 同一步操作**　`Mark ready` → `Preview · Ready`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Simulate save failure
Task | Owner | Status
Preview | Anya | Ready ✓
Copy | Sam | In review
Preview · Ready
Undo update
Preview belongs to Anya. Copy remains with Sam.
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/monday/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/monday-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L119)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A project lead needs to distinguish a locally chosen status from a confirmed update.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#monday`

Reset before each trial. Keep the steps within a trial together. Open **Release notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　标记就绪，模拟保存失败，重回编辑，检查另一行状态未变化。

`Mark ready` → `Simulate save failure` → `Retry editing`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L80)

**Separate trial · 重置后另试**

**UX.md**　`Simulate save failure` → `Preview unchanged`　·　Undo / 返回　`Retry editing`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Retry editing
Task | Owner | Status
Preview | Anya | Pending
Copy | Sam | In review
Save failed · Preview unchanged
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Keep the status picker on the colored cell. A transition that triggers external work needs a consequence preview before saving the row.

状态就地编辑，会触发外部任务时先预览后果。

Put a labeled status picker directly in the status cell. Announce the result and restore the old value on rejection.

**Trade-off · 取舍**　A full editor for each routine change slows sequential updates.

**Check in your project · 项目验收**　Change two rows and reject the second. Only its previous status returns.

**Study prompt · 用户验证**　For production boards confirm each update by row ID. Ask which owner needs to retry and check unrelated rows.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Mintlify](https://github.com/Billy775326/frontend-md/wiki/Example-mintlify) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-monday) · [Notion →](https://github.com/Billy775326/frontend-md/wiki/Example-notion)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/monday.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L557) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

[↑ Compare · 返回对照图](#user-content-example-monday)
