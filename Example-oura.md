[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Oura · 每日趋势回顾

**Review a daily trend**

**给参与者的任务**　周中有一天没有记录。你会把它解释为数值很低吗？说说这周覆盖了几天。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A wearer reviewing a week wants to tell a missing recording from a measured low point.

**体验目标**　大地色摘要联动日期，缺测保留断点并说明原因。

Both images show the result of **Remove Wednesday**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Your week**
>
> Check the coverage of a weekly chart before interpreting its shape.

**Base example · 基础示例**　`Remove Wednesday` → `Wednesday missing`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Six readings recorded
M
T
W
T
F
S
S
Restore reading
Wednesday missing · No reading
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/oura-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/oura/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L70)

[![Oura · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png)

**Visual reference · 视觉参考**　Cream and earth tones with a high-contrast serif support calm narrative summaries.

## DESIGN.md + UX.md

Pair the visual week with a count of recorded days. Retain the missing day in the sequence and exclude it from coverage. 用覆盖天数解释缺测，周三仍占原位置，缺失值不会按零计算。

**Same action · 同一步操作**　`Remove Wednesday` → `Wednesday missing`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Six readings recorded
M
T
W
T
F
S
S
Restore reading
Wednesday missing · No reading
Check coverage
Recorded days
6 / 7
Wednesday has no sample
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/oura-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/oura/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L95)

[![Oura · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#oura`

Reset before each trial. Keep the steps within a trial together. Open **Coverage** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Coverage**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　移除周三记录，查覆盖天数，恢复后检查空缺已填。

`Remove Wednesday` → `Check coverage` → `Restore reading`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L54)

**Separate trial · 重置后另试**

**UX.md**　`Check coverage` → `7 of 7 days`　·　Undo / 返回　`Close coverage`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Seven readings recorded
M
T
W
T
F
S
S
Remove Wednesday
Daily readings
Close coverage
Coverage · Recorded days
7 of 7 days
~~~

</details>

## Review · 设计评审

Link a short daily summary to its dated trend points. Show missing readings as gaps with an explanation.

**Trade-off · 取舍**　A continuous line across missing days implies measurements that never happened.

**Check in your project · 项目验收**　Remove one day from the fixture. The graph and text summary both identify the missing reading.

**Study prompt · 用户验证**　For sensor uptime preserve gaps on the time axis. Ask whether Wednesday had a measured value or no sample.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/oura.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L901) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← NVIDIA](https://github.com/Billy775326/frontend-md/wiki/Example-nvidia) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Pinterest →](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest)
