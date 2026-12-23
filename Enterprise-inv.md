[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　DocDokuPLM · BOM check-in · 物料清单级联签入](https://github.com/Billy775326/frontend-md/wiki/Enterprise-plm)

# PLM / InvenTree · Compare bills of materials · 装配物料清单对比

> How are repeated parts compared across assemblies?　两个装配件的重复零件怎样对照？

[inventree/InvenTree · 08acf996](https://github.com/inventree/InvenTree/tree/08acf996380f3c020a5e94c5b77c8363d4e4a387) · [File change · 文件变更 2026-12-11](https://github.com/inventree/InvenTree/commit/6bca164b38d64e95f9f802c3ad05ffcde6775355) · [Project reference · 项目参考](https://docs.inventree.org/en/latest/manufacturing/bom/)

**Reading order · 阅读顺序**　Read each difference against the same pair of assemblies.　保持两侧装配件顺序，逐项读取差异。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design.png" width="49%" align="top" alt="InvenTree · Compare bills of materials · 装配物料清单对比 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux.png" width="49%" align="top" alt="InvenTree · Compare bills of materials · 装配物料清单对比 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design.png" width="100%" align="top" alt="InvenTree · Compare bills of materials · 装配物料清单对比 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/inv/design-ux.png" width="100%" align="top" alt="InvenTree · Compare bills of materials · 装配物料清单对比 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Criteria　差异字段

The difference set includes setup quantity and attrition.　差异字段包含准备量与损耗。

[BomCompare.tsx · L32–42](https://github.com/inventree/InvenTree/blob/08acf996380f3c020a5e94c5b77c8363d4e4a387/src/frontend/src/pages/part/bom/BomCompare.tsx#L32-L42)　`quantity` `reference` `inherited` `setup_quantity` `attrition`

### Matching　重复零件

Each side adds suffixes to distinguish repeated part IDs.　两侧都为重复部件标识追加后缀以便匹配。

[BomCompare.tsx · L279–314](https://github.com/inventree/InvenTree/blob/08acf996380f3c020a5e94c5b77c8363d4e4a387/src/frontend/src/pages/part/bom/BomCompare.tsx#L279-L314)　`sub_part` `primaryPartIds` `secondaryPartIds` `_dup`

### Filter　差异过滤

Match filters precede sorting by part name.　按是否匹配过滤，再按名称排序。

[BomCompare.tsx · L332–352](https://github.com/inventree/InvenTree/blob/08acf996380f3c020a5e94c5b77c8363d4e4a387/src/frontend/src/pages/part/bom/BomCompare.tsx#L332-L352)　`different` `common` `match` `localeCompare`

## UX proposals · 体验建议

**Criteria　差异字段**　Distinguish consumption changes from reference-only edits.　区分用量变化和纯位号变动。

**Matching　重复零件**　Expose row references so reviewers can check the pairing.　并排保留位号，让评审者核对重复行配对。

**Filter　差异过滤**　Retain the selected part when changing comparison filters.　切换过滤时保留当前部件定位。

**Verify in source · 源码复核**　Trace repeated IDs before applying the difference filter.　先追踪重复标识，再核对差异筛选。

**Scope · 边界**　Matching does not establish engineering interchangeability.　匹配结果无法证明工程互换性。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/inv/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/inv/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/inv/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/inv/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　DocDokuPLM · BOM check-in · 物料清单级联签入](https://github.com/Billy775326/frontend-md/wiki/Enterprise-plm)
