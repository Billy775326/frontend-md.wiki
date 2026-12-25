**Cal.com · 会议时段预约**

**Reserve a meeting slot**　Review the same appointment in both cities together. Mark the date rollover explicitly so changing display zones cannot reschedule the meeting. 把两地日期并排复核，标明东京已是次日，切换时区不改预约时刻。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　伦敦的同事把会议定在晚上。东京同事应该在哪一天几点加入？请证明是同一场预约。

<a name="example-cal"></a>

**Same action · 同一步操作**　`Tokyo` → `May 06`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png" width="49%" align="top" alt="Cal.com · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png" width="49%" align="top" alt="Cal.com · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png" width="100%" align="top" alt="Cal.com · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png" width="100%" align="top" alt="Cal.com · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-cal)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Design review · 30 min**
>
> Check a meeting invitation from a different time zone.

**Base example · 基础示例**　`Tokyo` → `May 06`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
London
Tokyo
Local start time
May 06 · 07:30 JST
May 05 · 22:30 UTC
The reservation instant stays fixed.
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cal/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cal-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L27)

**Visual reference · 视觉参考**　White space, rounded controls and one black action suit a sequential selection.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白底时段旁显示时区，跨日切换后确认页保留同一时刻。

**Same action · 同一步操作**　`Tokyo` → `May 06`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
May 05 UTC
+9 hours
May 06 JST
London
Tokyo
Local start time
May 06 · 07:30 JST
May 05 · 22:30 UTC
The reservation instant stays fixed.
Check both dates
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/cal/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cal-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L27)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A coordinator in London scheduling with Tokyo needs to communicate the correct date across midnight.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cal`

Reset before each trial. Keep the steps within a trial together. Open **Invitation** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Invitation**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切换东京，核对两个日期，再回伦敦确认预约时刻没有改变。

`Tokyo` → `Check both dates` → `London`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L18)

**Separate trial · 重置后另试**

**UX.md**　`Check both dates` → `Next day · 07:30`　·　Undo / 返回　`Single timezone`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
London
Tokyo
Local start time
May 05 · 23:30 BST
May 05 · 22:30 UTC
The reservation instant stays fixed.
Single timezone
City | Local start
London | May 05 · 23:30
Tokyo | Next day · 07:30
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Keep the zone control beside the white slot grid. Recheck both calendar dates when a zone change moves the chosen instant past midnight.

时区紧邻时段，跨日后复核双方日期。

Keep date and time zone beside available slots. Confirm the full local date before booking.

**Trade-off · 取舍**　A separate time-zone settings page hides the basis of the displayed times.

**Check in your project · 项目验收**　Change zones across a day boundary and verify the confirmation reflects the same instant.

**Study prompt · 用户验证**　For remote interviews show local dates in invitations. Ask each attendee for the start day in their own zone.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Basecamp](https://github.com/Billy775326/frontend-md/wiki/Example-basecamp) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-cal) · [Gamma →](https://github.com/Billy775326/frontend-md/wiki/Example-gamma)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/cal.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L501) · [13. Localization](https://github.com/Billy775326/frontend-md/blob/main/UX.md#13-localization)

[↑ Compare · 返回对照图](#user-content-example-cal)
