[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　InvenTree · Compare bills of materials · 装配物料清单对比](https://github.com/Billy775326/frontend-md/wiki/Enterprise-inv)

# PLM / DocDokuPLM · BOM check-in · 物料清单级联签入

> Does dismissing the revision note stop a cascade check-in?　取消填写修订说明会终止级联签入吗？

[docdoku/docdoku-plm-front · 95bdbe3d](https://github.com/docdoku/docdoku-plm-front/tree/95bdbe3d45f2f271ea7c5c057e38229b42ec5c03) · [File change · 文件变更 2016-06-27](https://github.com/docdoku/docdoku-plm-front/commit/1f04c4bb784f64d34b05deee5cfd2b96c30d1737) · [Project reference · 项目参考](https://github.com/docdoku/docdoku-plm-front)

**Reading order · 阅读顺序**　Read component identity, revision and lock owner on the same row. Treat cascade as a distinct scope.　在同一行核对部件、版本与签出人，将级联动作的影响范围单独标识。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png" width="49%" align="top" alt="DocDokuPLM · BOM check-in · 物料清单级联签入 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png" width="49%" align="top" alt="DocDokuPLM · BOM check-in · 物料清单级联签入 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design.png" width="100%" align="top" alt="DocDokuPLM · BOM check-in · 物料清单级联签入 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/plm/design-ux.png" width="100%" align="top" alt="DocDokuPLM · BOM check-in · 物料清单级联签入 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Component state　部件状态

The template distinguishes own and other checkouts and shows the checkout user.　模板区分本人和他人签出，并显示签出人。

[bom_item.html · L7–44](https://github.com/docdoku/docdoku-plm-front/blob/95bdbe3d45f2f271ea7c5c057e38229b42ec5c03/app/product-structure/js/templates/bom_item.html#L7-L44)　`isCheckoutByConnectedUser` `getNumber` `getVersion` `getCheckOutUserName`

### Cascade check-in　级联签入

The cancel handler calls cascade check-in with a null note in this revision.　此版本取消说明时仍调用级联签入函数，说明参数为空。

[bom_header_view.js · L78–106](https://github.com/docdoku/docdoku-plm-front/blob/95bdbe3d45f2f271ea7c5c057e38229b42ec5c03/app/product-structure/js/views/bom_header_view.js#L78-L106)　`checkedPath` `cascadeCheckin` `prompt-cancel` `iterationNote`

### Selection scope　选择范围

The toolbar evaluates selection count and permissions.　工具栏根据选择数量和权限更新可用性。

[bom_header_view.js · L150–176](https://github.com/docdoku/docdoku-plm-front/blob/95bdbe3d45f2f271ea7c5c057e38229b42ec5c03/app/product-structure/js/views/bom_header_view.js#L150-L176)　`onOnePathSelected` `onSeveralPathSelected` `canCheckout`

## UX proposals · 体验建议

**Component state　部件状态**　Pair the lock icon with the owner and lifecycle state.　锁图标旁常显签出人与生命周期状态。

**Cascade check-in　级联签入**　Separate skipping the note from cancelling the operation. A true cancel must issue no request.　分开“跳过说明并签入”和“取消签入”，后者不应发出签入请求。

**Selection scope　选择范围**　Name the selected scope and explain why a cascade action is unavailable.　写清选中范围和级联入口禁用原因。

**Verify in source · 源码复核**　Trace both prompt handlers and check the argument passed on cancellation.　对照两个说明框回调，检查取消时传入的参数。

**Scope · 边界**　Historical frontend behavior only. The handler does not prove a server write succeeded.　仅涉及历史前端行为，调用函数无法证明服务端已写入。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/plm/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　InvenTree · Compare bills of materials · 装配物料清单对比](https://github.com/Billy775326/frontend-md/wiki/Enterprise-inv)
