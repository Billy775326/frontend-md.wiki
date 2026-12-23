[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Chase · 账户方案比较

**Compare account options**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Choose an account**
>
> Compare the balance requirements of two everyday accounts.

**Base example · 基础示例**　`Everyday Plus` → `Plus selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Everyday
No minimum balance
Everyday Plus
Minimum balance · $500
Everyday
Everyday Plus
Everyday Plus selected · Review $500 minimum
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/chase-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/chase/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L16)

[![Chase · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png)

**Visual reference · 视觉参考**　Blue navigation and a distinct green account-opening action give browsing and commitment separate roles.

## DESIGN.md + UX.md

Compare the minimum requirement before opening an application. Retain the selected product and show its threshold again at review. 按当前账户类型核对最低余额门槛，切换产品时复核内容跟着更新。

**UX.md**　`Review account minimum` → `Everyday · No minimum`　·　Undo / 返回　`Close requirements`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Everyday
No minimum balance
Everyday Plus
Minimum balance · $500
Everyday
Everyday Plus
Everyday selected · No minimum
Close requirements
Account | Requirement
Everyday · No minimum | None
Everyday Plus | $500
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/chase-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/chase/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L12)

[![Chase · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#chase`

Choose a version and reset before each action. Open **Account terms** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Account terms**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Align conditions across options and place a single application step after selection.

蓝色用于浏览，绿色申请入口跟随选择，提交前显示对应条件。

**Trade-off · 取舍**　Repeating the strongest action beside every condition interrupts comparison.

**Check in your project · 项目验收**　Change the chosen account and verify the next step names the new option and its conditions.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/chase.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L685) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Binance](https://github.com/Billy775326/frontend-md/wiki/Example-binance) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [Coinbase →](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase)
