[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Ramp · 缺失凭据补交

**Resolve missing receipts**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ramp/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L741) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L103)

## DESIGN.md

**Visual reference · 视觉参考**　Neutral stone surfaces and one acid-lime action give a queue a clear next step.

The main task comes first. **Trip report** follows below. 主任务在上，相关资料在页面下方。

[![Ramp · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/ramp/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L148)

**UX.md**　`Failed receipts only` → `1 file needs attention`　·　Undo / 返回　`Show all expenses`

Filter the queue to failed files while retaining the affected expense. On successful retry replace the empty queue with an explicit completion state. 只处理失败的酒店凭证，重试成功时显示队列已清空，退出筛选核对火车票。

[![Ramp · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ramp-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ramp`

`Retry hotel` → `Hotel receipt attached`

Reset the UX version before trying the second image. **UX.md**　`Failed receipts only` → `1 file needs attention`　·　Undo / 返回　`Show all expenses`

切换到第二版并重置，再按上面的操作复现右图。打开 **Trip report**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Filter expenses missing evidence and attach a receipt to the selected charge. Show upload progress within that record.

亮色入口跟随当前费用，上传进度按记录显示，失败单独重试。

**Trade-off · 取舍**　A single undifferentiated upload area risks attaching files to the wrong expense.

**Check in your project · 项目验收**　Start two uploads, fail one and retry it. Only the intended record changes.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/ramp.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← PayPal](https://github.com/Billy775326/frontend-md/wiki/Example-paypal) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Revolut →](https://github.com/Billy775326/frontend-md/wiki/Example-revolut)
