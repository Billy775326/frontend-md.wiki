**Vodafone · 通信套餐余量核对**

**Check mobile plan allowances**　Compare cycles as signed changes in each allowance’s own unit. Reverse the signs when the selected period changes. 按各自单位计算与另一周期的差值，切换月份后同步翻转差值方向。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　查五月可用的漫游流量。它与本地流量、通话额度各用什么单位，何时重置？

<a name="example-vodafone"></a>

**Same action · 同一步操作**　`May cycle` → `Resets June 1`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png" width="49%" align="top" alt="Vodafone · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png" width="49%" align="top" alt="Vodafone · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png" width="100%" align="top" alt="Vodafone · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png" width="100%" align="top" alt="Vodafone · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-vodafone)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Plan allowances**
>
> Compare the included allowances for each billing cycle.

**Base example · 基础示例**　`May cycle` → `Resets June 1`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
April cycle
May cycle
Data
18 GB
Calls
88 min
Roaming
5 GB
Resets June 1 · All allowances
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/vodafone/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vodafone-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L187)

**Visual reference · 视觉参考**　Large photographic headlines transition to white content bands for practical details.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白底分列流量、分钟与漫游额度，各自显示单位和重置日期。

**Same action · 同一步操作**　`May cycle` → `Resets June 1`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
April cycle
May cycle
Data
18 GB
Calls
88 min
Roaming
5 GB
Resets June 1 · All allowances
Compare cycles
Allowance after switch
Domestic data
Roaming
18 GB
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/vodafone/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vodafone-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L229)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A subscriber comparing cycles wants to distinguish remaining roaming data from domestic allowance.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#vodafone`

Reset before each trial. Keep the steps within a trial together. Open **Plan details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Plan details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切到五月，查看两期差异，再回四月核对变化方向和单位。

`May cycle` → `Compare cycles` → `April cycle`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L141)

**Separate trial · 重置后另试**

**UX.md**　`Compare cycles` → `−14 GB`　·　Undo / 返回　`Single cycle`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
April cycle
May cycle
Data
4 GB
Calls
40 min
Roaming
1 GB
Resets May 1 · All allowances
Single cycle
April minus May
−14 GB data
−48 min calls
−4 GB roaming
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Keep each allowance beside its own unit and renewal date. Shared family limits need a separate group before individual totals can be read.

各额度独立标明单位和重置日期，家庭共享额度另列。

Use distinct labeled meters for data, minutes and roaming. Keep the reset date adjacent to each allowance.

**Trade-off · 取舍**　An aggregate percentage mixes unrelated units and periods.

**Check in your project · 项目验收**　Change billing period and verify each meter shows the right unit, date and remaining allowance.

**Study prompt · 用户验证**　For cloud quotas keep units and renewal dates with each meter. Ask for roaming only and listen for the domestic value.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Uber](https://github.com/Billy775326/frontend-md/wiki/Example-uber) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-vodafone) · [WIRED →](https://github.com/Billy775326/frontend-md/wiki/Example-wired)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/vodafone.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L973) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-vodafone)
