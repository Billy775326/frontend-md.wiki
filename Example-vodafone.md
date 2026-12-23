[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Vodafone · 通信套餐余量核对

**Check mobile plan allowances**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/vodafone/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L973) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L223)

## DESIGN.md

**Visual reference · 视觉参考**　Large photographic headlines transition to white content bands for practical details.

The main task comes first. **Plan details** follows below. 主任务在上，相关资料在页面下方。

[![Vodafone · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/vodafone/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L271)

**UX.md**　`Compare cycles` → `−14 GB`　·　Undo / 返回　`Single cycle`

Compare cycles as signed changes in each allowance’s own unit. Reverse the signs when the selected period changes. 按各自单位计算与另一周期的差值，切换月份后同步翻转差值方向。

[![Vodafone · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vodafone-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#vodafone`

`May cycle` → `Resets June 1`

Reset the UX version before trying the second image. **UX.md**　`Compare cycles` → `−14 GB`　·　Undo / 返回　`Single cycle`

切换到第二版并重置，再按上面的操作复现右图。打开 **Plan details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use distinct labeled meters for data, minutes and roaming. Keep the reset date adjacent to each allowance.

白底分列流量、分钟与漫游额度，各自显示单位和重置日期。

**Trade-off · 取舍**　An aggregate percentage mixes unrelated units and periods.

**Check in your project · 项目验收**　Change billing period and verify each meter shows the right unit, date and remaining allowance.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/vodafone.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Uber](https://github.com/Billy775326/frontend-md/wiki/Example-uber) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [WIRED →](https://github.com/Billy775326/frontend-md/wiki/Example-wired)
