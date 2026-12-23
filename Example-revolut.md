[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Revolut · 多账户余额切换

**Switch account balances**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/revolut/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L749) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L117)

## DESIGN.md

**Visual reference · 视觉参考**　Saturated product colors against black offer distinct account surfaces.

The main task comes first. **Wallet notes** follows below. 主任务在上，相关资料在页面下方。

[![Revolut · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/revolut/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L171)

**UX.md**　`Hide amounts` → `••••`　·　Undo / 返回　`Reveal amounts`

Offer a discreet balance view while retaining account and currency labels. Keep amounts masked during account changes and restore the active ledger only. 在公共场合隐藏余额和流水金额，切换账户时继续隐藏，恢复后显示当前币种。

[![Revolut · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#revolut`

`Travel · EUR` → `€820.00`

Reset the UX version before trying the second image. **UX.md**　`Hide amounts` → `••••`　·　Undo / 返回　`Reveal amounts`

切换到第二版并重置，再按上面的操作复现右图。打开 **Wallet notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pair each colored selector with a currency code and account label. Update history and balance as one view.

彩色账户选择器配名称和币种，快速切换时余额与流水保持同一归属。

**Trade-off · 取舍**　Color-only account navigation makes similar accounts hard to tell apart.

**Check in your project · 项目验收**　Switch rapidly between two accounts and delay the first response. Its history cannot replace the second.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/revolut.md) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[← Ramp](https://github.com/Billy775326/frontend-md/wiki/Example-ramp) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Square →](https://github.com/Billy775326/frontend-md/wiki/Example-squareup)
