[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Mercury · 待处理发票审核

**Review incoming invoices**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mercury/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L717) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L67)

## DESIGN.md

**Visual reference · 视觉参考**　Deep violet framing transitions into pale detail surfaces suited to reading documents.

The main task comes first. **Invoice notes** follows below. 主任务在上，相关资料在页面下方。

[![Mercury · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mercury/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L97)

**UX.md**　`Magnify first character` → `Scan · B`　·　Undo / 返回　`Fit reference`

Isolate the ambiguous first glyph at document scale. Refresh only the extracted character after correction, preserving the original scan. 把原件与识别值容易混淆的首字符放大核对，更正只影响识别侧。

[![Mercury · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mercury`

`Correct reference` → `Reference matched`

Reset the UX version before trying the second image. **UX.md**　`Magnify first character` → `Scan · B`　·　Undo / 返回　`Fit reference`

切换到第二版并重置，再按上面的操作复现右图。打开 **Invoice notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Put the invoice beside extracted values, with a link from each field to its source line.

浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

**Trade-off · 取舍**　A summary total alone cannot expose a misread reference.

**Check in your project · 项目验收**　Correct one extracted value and confirm the source image and other fields remain unchanged.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/mercury.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Mastercard](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [NerdWallet →](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet)
