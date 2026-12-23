[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Revolut · 多账户余额切换

**Switch account balances**

**给参与者的任务**　正在共享屏幕，请换到旅行账户但别露出任何金额。如何确认没有进错账户？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A traveler sharing a screen needs to switch accounts without disclosing balances or line amounts.

**体验目标**　彩色账户选择器配名称和币种，快速切换时余额与流水保持同一归属。

Both images show the result of **Travel · EUR**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **My accounts**
>
> Review balances and transactions in the matching currency.

**Base example · 基础示例**　`Travel · EUR` → `€820.00`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Daily · GBP
Travel · EUR
Travel
Travel · EUR
€820.00
Rail ticket · −€42
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/revolut-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/revolut/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L117)

[![Revolut · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design.png)

**Visual reference · 视觉参考**　Saturated product colors against black offer distinct account surfaces.

## DESIGN.md + UX.md

Offer a discreet balance view while retaining account and currency labels. Keep amounts masked during account changes and restore the active ledger only. 在公共场合隐藏余额和流水金额，切换账户时继续隐藏，恢复后显示当前币种。

**Same action · 同一步操作**　`Travel · EUR` → `€820.00`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Account
Travel
Currency
EUR
Amounts
Visible
Hide amounts
Daily · GBP
Travel · EUR
Travel
Travel · EUR
€820.00
Rail ticket · −€42
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/revolut-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/revolut/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L171)

[![Revolut · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/revolut-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#revolut`

Reset before each trial. Keep the steps within a trial together. Open **Wallet notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Wallet notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　隐藏金额，切换欧元旅行账户，回到英镑账户再显示金额。

`Hide amounts` → `Travel · EUR` → `Daily · GBP` → `Reveal amounts`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L88)

**Separate trial · 重置后另试**

**UX.md**　`Hide amounts` → `••••`　·　Undo / 返回　`Reveal amounts`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Reveal amounts
Daily · GBP
Travel · EUR
Daily
Daily · GBP
••••
Books · −••••
~~~

</details>

## Review · 设计评审

Pair each colored selector with a currency code and account label. Update history and balance as one view.

**Trade-off · 取舍**　Color-only account navigation makes similar accounts hard to tell apart.

**Check in your project · 项目验收**　Switch rapidly between two accounts and delay the first response. Its history cannot replace the second.

**Study prompt · 用户验证**　For a family dashboard redact dependent totals too. Inspect account names, currency and each visible transaction for leakage.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/revolut.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L749) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[← Ramp](https://github.com/Billy775326/frontend-md/wiki/Example-ramp) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Square →](https://github.com/Billy775326/frontend-md/wiki/Example-squareup)
