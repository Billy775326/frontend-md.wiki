[Gallery · 全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [Index · 查找案例](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

[WMS](https://github.com/Billy775326/frontend-md/wiki/Gallery-workflow-WMS) / Warehouse clerk · 仓管员

# WMS / Transfer completion · 调拨完结

> When can a transfer be marked complete? · 什么条件下可以完结调拨？

**Role · 岗位**　Warehouse clerk · 仓管员　　**Design language · 设计语言**　Tabbed record · 页签详情

**Same action · 同一步操作**　Inspect issued status · 查看已签发状态

<a name="pair"></a>

<a name="pair-stock"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design.png" width="49%" align="top" alt="Transfer completion · 调拨完结 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux.png" width="49%" align="top" alt="Transfer completion · 调拨完结 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design.png" width="100%" align="top" alt="Transfer completion · 调拨完结 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/stock/design-ux.png" width="100%" align="top" alt="Transfer completion · 调拨完结 · DESIGN.md + UX.md"></picture>

[↑ Back · 回到缩略图](#user-content-pair-stock)

</details>

**DESIGN.md**　Keep the allocation tab near the order actions. · 分配页签与订单动作相邻。

**DESIGN.md + UX.md**　Keep allocation context while showing when completion is possible. · 保留分配上下文并显示完结条件。

**Try it · 试一试**　Open allocations, complete the issued transfer and check the tab label. Undo to recover the allocation view. · 打开已分配页签，完结已签发调拨，核对页签名称。撤销恢复分配视图。

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#stock` · Transfer completion · 调拨完结

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/stock/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/stock/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/stock/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/stock/demo.js)

## Reference project · 参考项目

[InvenTree · 08acf996](https://github.com/inventree/InvenTree/tree/08acf996380f3c020a5e94c5b77c8363d4e4a387) · [File change · 文件变更 2026-12-11](https://github.com/inventree/InvenTree/commit/6bca164b38d64e95f9f802c3ad05ffcde6775355) · [Reference · 项目参考](https://github.com/inventree/InvenTree/tree/08acf996380f3c020a5e94c5b77c8363d4e4a387)

**More in WMS · 同类案例**　[Transfer validation · 调拨预留与确认](https://github.com/Billy775326/frontend-md/wiki/Enterprise-pick) · [Barcode picking · 扫码拣货](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scan) · [Outbound picking · 出库拣货分配](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms)
