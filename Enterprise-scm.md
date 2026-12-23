[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　Odoo · Replenishment rules · 补货规则](https://github.com/Billy775326/frontend-md/wiki/Enterprise-supply)

# SCM / frePPLe · Purchase order status · 采购计划与入库

> When does completion imply a stock increase?　采购执行完成时，库存是否已经增加？

[frePPLe/frepple · 23f2924b](https://github.com/frePPLe/frepple/tree/23f2924b4978361597c660ad411ae989cbf38b52) · [File change · 文件变更 2026-10-21](https://github.com/frePPLe/frepple/commit/884aea0c58e3d296289a950e9ecfc655d98c6c44) · [Project reference · 项目参考](https://frepple.com/docs/current/model-reference/purchase-orders.html)

**Reading order · 阅读顺序**　Follow the grid from order reference to dates. Read status against the model definition.　沿采购订单表从引用号读到发出与接收日期，再按数据模型解释状态。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png" width="49%" align="top" alt="frePPLe · Purchase order status · 采购计划与入库 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png" width="49%" align="top" alt="frePPLe · Purchase order status · 采购计划与入库 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design.png" width="100%" align="top" alt="frePPLe · Purchase order status · 采购计划与入库 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scm/design-ux.png" width="100%" align="top" alt="frePPLe · Purchase order status · 采购计划与入库 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Order identity　订单定位

Stock urgency and supplier are separate columns.　库存紧急度与供应商分别成列。

[purchasing.py · L795–836](https://github.com/frePPLe/frepple/blob/23f2924b4978361597c660ad411ae989cbf38b52/freppledb/input/views/purchasing.py#L795-L836)　`reference` `computed_color` `item` `location` `supplier`

### Ordering and receipt　发出与接收

Ordering and receipt dates have different column labels.　计划发出与接收是两列日期。

[purchasing.py · L837–858](https://github.com/frePPLe/frepple/blob/23f2924b4978361597c660ad411ae989cbf38b52/freppledb/input/views/purchasing.py#L837-L858)　`startdate` `enddate` `quantity` `status`

### Stock effect　库存影响

Completed means executed before the stock increase. Closed includes delivery and stock increase.　completed 表示已执行且尚未增加库存，closed 表示已交付且库存已增加。

[purchase-orders.rst · L29–44](https://github.com/frePPLe/frepple/blob/23f2924b4978361597c660ad411ae989cbf38b52/doc/model-reference/purchase-orders.rst#L29-L44)　`proposed` `approved` `confirmed` `completed` `closed`

## UX proposals · 体验建议

**Order identity　订单定位**　Keep reference visible horizontally and add text for urgency.　横向滚动时固定引用号，紧急度补文字。

**Ordering and receipt　发出与接收**　Show both labels when comparing delivery windows.　比较交货窗口时保留两种日期标签，避免只写开始和结束。

**Stock effect　库存影响**　Explain the stock consequence beside the status instead of relying on color.　状态旁直写库存影响，避免只凭颜色推断已入库。

**Verify in source · 源码复核**　Find the distinction between completed and closed in the model.　从模型定义解释 completed 与 closed 对库存的不同含义。

**Scope · 边界**　The model describes semantics. No supplier lead times are available.　模型描述状态语义，此处没有供应商实际交期。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scm/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　Odoo · Replenishment rules · 补货规则](https://github.com/Billy775326/frontend-md/wiki/Enterprise-supply)
