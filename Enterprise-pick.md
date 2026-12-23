[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　OpenBoxes · Outbound picking · 出库拣货分配](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms)

# WMS / Odoo · Transfer validation · 调拨预留与确认

> When does validation take priority over reservation?　何时应突出确认调拨而非预留？

[odoo/odoo · 29b724d9](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db) · [File change · 文件变更 2026-09-16](https://github.com/odoo/odoo/commit/14313fc90a302259ea85e0bec5fb0a70eedf306d) · [Project reference · 项目参考](https://github.com/odoo/odoo/tree/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db)

**Reading order · 阅读顺序**　Compare the transfer list with form header controls.　对照调拨清单的库位和表头动作。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png" width="49%" align="top" alt="Odoo · Transfer validation · 调拨预留与确认 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png" width="49%" align="top" alt="Odoo · Transfer validation · 调拨预留与确认 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design.png" width="100%" align="top" alt="Odoo · Transfer validation · 调拨预留与确认 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pick/design-ux.png" width="100%" align="top" alt="Odoo · Transfer validation · 调拨预留与确认 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Transfer　调拨方向

The list separates source, destination and deadline.　清单区分来源、目的库位与截止日期。

[stock_picking_views.xml · L72–92](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/stock/views/stock_picking_views.xml#L72-L92)　`location_id` `location_dest_id` `date_deadline`

### Reserve　预留与确认

Reservation and validation have independent visibility checks.　预留有单独的可见条件，确认有主次两种样式。

[stock_picking_views.xml · L176–181](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/stock/views/stock_picking_views.xml#L176-L181)　`action_assign` `show_check_availability` `button_validate` `validate_button_style`

### Signature　签收入口

Signature depends on an existing completed outgoing transfer and signature state.　签名入口检查已存在的出库单、完成状态和签名状态。

[stock_picking_views.xml · L182–185](https://github.com/odoo/odoo/blob/29b724d9d1df2da6df07f9e6b79a7bdefc40a8db/addons/stock/views/stock_picking_views.xml#L182-L185)　`picking_type_code` `outgoing` `done` `is_signed`

## UX proposals · 体验建议

**Transfer　调拨方向**　Preserve both endpoints while scrolling.　横向浏览时同时保留调拨起点与终点。

**Reserve　预留与确认**　Explain why stock can be reserved before validating a movement.　在预留旁说明与实际确认移动的区别。

**Signature　签收入口**　Show signature status without repeating the signing action.　已签收时保留状态，避免重复签名入口。

**Verify in source · 源码复核**　Locate the style flag and signature guard.　核对确认样式与签名显示条件。

**Scope · 边界**　No transfer, signature or stock reservation is performed.　没有执行调拨、签名或库存预留。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pick/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　OpenBoxes · Outbound picking · 出库拣货分配](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms)
