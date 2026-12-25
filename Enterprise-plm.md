**BOM check-in · 物料清单级联签入**

Does dismissing the revision note stop a cascade check-in? · 取消填写修订说明会终止级联签入吗？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Product Lifecycle Management (PLM) · 产品生命周期管理

**Role · 岗位**　Design engineer · 设计工程师　　**Design language · 设计语言**　Revision dialog · 版本对话框

<a name="pair"></a>

**Same action · 同一步操作**　Open cascade check-in · 打开级联签入

<a name="pair-plm"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-en.png" width="49%" align="top" alt="BOM check-in · 物料清单级联签入 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux-en.png" width="49%" align="top" alt="BOM check-in · 物料清单级联签入 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-en.png" width="100%" align="top" alt="BOM check-in · 物料清单级联签入 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux-en.png" width="100%" align="top" alt="BOM check-in · 物料清单级联签入 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-plm)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Read component identity, revision and lock owner on the same row. Treat cascade as a distinct scope. · 在同一行核对部件、版本与签出人，将级联动作的影响范围单独标识。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Separate cancelling the action from skipping the note. · 区分取消签入与跳过说明。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#plm` · BOM check-in · 物料清单级联签入

**Try it · 试一试**　Cancel and check the checkout owners. Reopen and skip the note to complete check-in without a revision message. · 取消后核对签出人，再打开并跳过说明，完成无说明签入。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Temporary dialog · 临时弹窗](https://github.com/Billy775326/frontend-md/blob/main/patterns/overlays/dialog.md)　List affected assemblies inside the check-in prompt. Cancelling preserves checkout ownership, while skipping the note still requires a named check-in action.

签入弹窗列出级联范围，取消保留签出，跳过说明仍须明确签入。

- **Component state · 部件状态**　Pair the lock icon with the owner and lifecycle state. · 锁图标旁常显签出人与生命周期状态。

- **Cascade check-in · 级联签入**　Separate skipping the note from cancelling the operation. A true cancel must issue no request. · 分开“跳过说明并签入”和“取消签入”，后者不应发出签入请求。

- **Selection scope · 选择范围**　Name the selected scope and explain why a cascade action is unavailable. · 写清选中范围和级联入口禁用原因。

## See also · 参见

[Compare bills of materials · 装配物料清单对比](https://github.com/Billy775326/frontend-md/wiki/Enterprise-inv)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[DocDokuPLM · 95bdbe3d](https://github.com/docdoku/docdoku-plm-front/tree/95bdbe3d45f2f271ea7c5c057e38229b42ec5c03) · [File change · 文件变更 2016-06-27](https://github.com/docdoku/docdoku-plm-front/commit/1f04c4bb784f64d34b05deee5cfd2b96c30d1737) · [Reference · 项目参考](https://github.com/docdoku/docdoku-plm-front)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/demo.js)
