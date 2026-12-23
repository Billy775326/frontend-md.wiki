[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Oura · 每日趋势回顾

**Review a daily trend**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/oura/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L901) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L106)

## DESIGN.md

**Visual reference · 视觉参考**　Cream and earth tones with a high-contrast serif support calm narrative summaries.

The main task comes first. **Coverage** follows below. 主任务在上，相关资料在页面下方。

[![Oura · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/oura/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L137)

**UX.md**　`Check coverage` → `7 of 7 days`　·　Undo / 返回　`Close coverage`

Pair the visual week with a count of recorded days. Retain the missing day in the sequence and exclude it from coverage. 用覆盖天数解释缺测，周三仍占原位置，缺失值不会按零计算。

[![Oura · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/oura-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#oura`

`Remove Wednesday` → `Wednesday missing`

Reset the UX version before trying the second image. **UX.md**　`Check coverage` → `7 of 7 days`　·　Undo / 返回　`Close coverage`

切换到第二版并重置，再按上面的操作复现右图。打开 **Coverage**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Link a short daily summary to its dated trend points. Show missing readings as gaps with an explanation.

大地色摘要联动日期，缺测保留断点并说明原因。

**Trade-off · 取舍**　A continuous line across missing days implies measurements that never happened.

**Check in your project · 项目验收**　Remove one day from the fixture. The graph and text summary both identify the missing reading.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/oura.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← NVIDIA](https://github.com/Billy775326/frontend-md/wiki/Example-nvidia) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Pinterest →](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest)
