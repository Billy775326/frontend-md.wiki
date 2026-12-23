[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Chase · 账户方案比较

**Compare account options**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/chase/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L685) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L16)

## DESIGN.md

**Visual reference · 视觉参考**　Blue navigation and a distinct green account-opening action give browsing and commitment separate roles.

The main task comes first. **Account terms** follows below. 主任务在上，相关资料在页面下方。

[![Chase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/chase/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L12)

**UX.md**　`Review account minimum` → `Everyday · No minimum`　·　Undo / 返回　`Close requirements`

Compare the minimum requirement before opening an application. Retain the selected product and show its threshold again at review. 按当前账户类型核对最低余额门槛，切换产品时复核内容跟着更新。

[![Chase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#chase`

`Everyday Plus` → `Plus selected`

Reset the UX version before trying the second image. **UX.md**　`Review account minimum` → `Everyday · No minimum`　·　Undo / 返回　`Close requirements`

切换到第二版并重置，再按上面的操作复现右图。打开 **Account terms**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Align conditions across options and place a single application step after selection.

蓝色用于浏览，绿色申请入口跟随选择，提交前显示对应条件。

**Trade-off · 取舍**　Repeating the strongest action beside every condition interrupts comparison.

**Check in your project · 项目验收**　Change the chosen account and verify the next step names the new option and its conditions.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/chase.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Binance](https://github.com/Billy775326/frontend-md/wiki/Example-binance) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Coinbase →](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase)
