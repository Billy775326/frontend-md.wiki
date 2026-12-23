[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Cal.com · 会议时段预约

**Reserve a meeting slot**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cal-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cal/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L27)

[![Cal.com · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design.png)

**Visual reference · 视觉参考**　White space, rounded controls and one black action suit a sequential selection.

## DESIGN.md + UX.md

Review the same appointment in both cities together. Mark the date rollover explicitly so changing display zones cannot reschedule the meeting. 把两地日期并排复核，标明东京已是次日，切换时区不改预约时刻。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/cal-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/cal/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L27)

[![Cal.com · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cal-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cal`

Choose a version and reset before each action. Open **Invitation** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Invitation**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep date and time zone beside available slots. Confirm the full local date before booking.

白底时段旁显示时区，跨日切换后确认页保留同一时刻。

**Trade-off · 取舍**　A separate time-zone settings page hides the basis of the displayed times.

**Check in your project · 项目验收**　Change zones across a day boundary and verify the confirmation reflects the same instant.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/cal.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L501) · [13. Localization](https://github.com/Billy775326/frontend-md/blob/main/UX.md#13-localization)

---

[← Basecamp](https://github.com/Billy775326/frontend-md/wiki/Example-basecamp) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Gamma →](https://github.com/Billy775326/frontend-md/wiki/Example-gamma)
