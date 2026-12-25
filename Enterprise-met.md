**Question alerts · 查询提醒**

Can the analyst distinguish trigger direction from frequency? · 分析师如何分清触发方向和检查频率？

[Enterprise Applications & Administration · 企业应用与管理后台](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

**Category · 类别**　Business Intelligence (BI) · 商业智能

**Role · 岗位**　Analyst · 分析师　　**Design language · 设计语言**　Alert builder · 提醒配置

<a name="pair"></a>

**Same action · 同一步操作**　Select below goal · 选择低于目标

<a name="pair-met"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-en.png" width="49%" align="top" alt="Question alerts · 查询提醒 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux-en.png" width="49%" align="top" alt="Question alerts · 查询提醒 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-en.png" width="100%" align="top" alt="Question alerts · 查询提醒 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux-en.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/met/design-ux-en.png" width="100%" align="top" alt="Question alerts · 查询提醒 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair-met)

</details>

Local simulation with fictional records. Billy is a sample alias. Projects are design references. 模拟数据仅供本地交互，Billy 为示例昵称。参考项目不提供这些业务记录。

<a name="design"></a>

## DESIGN.md

Separate alert conditions, schedule and save feedback. · 将提醒条件、检查频率与保存反馈分组。

<a name="design-ux"></a>

## DESIGN.md + UX.md

Restate trigger direction and frequency together. · 在保存前一并复核方向与检查频率。

<a name="trial"></a>

## Walkthrough · 操作流程

[Download ZIP · 下载并解压](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html` → `#met` · Question alerts · 查询提醒

**Try it · 试一试**　Set the goal to 80 and select daily. Check the direction and schedule before saving locally. · 设目标为 80、周期为每天，保存前核对低于目标的触发方向。

Undo after confirmation to revisit the input. Reset returns this case to its initial state. 确认后可撤销并继续编辑，重置只影响当前示例。

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Let the alert summary read the direction, target and cadence together. A changed query needs a fresh metric check before reusing that threshold.

提醒摘要同时核对方向、目标与周期，换查询后复核指标。

- **Trigger · 目标方向**　Repeat the selected direction near save. · 保存前重述所选触发方向。

- **Schedule · 检查周期**　Translate a custom schedule into readable timing. · 将自定义周期转述为可读的检查时间。

- **Save · 创建与更新**　Keep trigger and schedule editable after a failed save. · 保存失败保留触发条件和周期供修改。

## See also · 参见

[Drill to detail · 图表明细下钻](https://github.com/Billy775326/frontend-md/wiki/Enterprise-bi)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 交互问题](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)

## References · 参考资料

[Metabase · 946506f5](https://github.com/metabase/metabase/tree/946506f58eccd6b1017181379a9eddaa6e99ec97) · [File change · 文件变更 2026-11-13](https://github.com/metabase/metabase/commit/a5bb0cb88269ae5c9ce744d3f15a38df197e181a) · [Reference · 项目参考](https://github.com/metabase/metabase/tree/946506f58eccd6b1017181379a9eddaa6e99ec97)

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/met/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/met/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/met/WORKFLOW.md) · [demo.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/met/demo.js)
