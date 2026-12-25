**Chase · 账户方案比较**

**Compare account options**　Compare the minimum requirement before opening an application. Retain the selected product and show its threshold again at review. 按当前账户类型核对最低余额门槛，切换产品时复核内容跟着更新。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　同一组样例里，哪种账户有余额门槛？切换选择后你看到的条件属于哪一种？

<a name="example-chase"></a>

**Same action · 同一步操作**　`Everyday Plus` → `Plus selected`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png" width="49%" align="top" alt="Chase · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png" width="49%" align="top" alt="Chase · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design.png" width="100%" align="top" alt="Chase · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/chase-design-ux.png" width="100%" align="top" alt="Chase · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-chase)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/chase/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/chase-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L16)

**Visual reference · 视觉参考**　Blue navigation and a distinct green account-opening action give browsing and commitment separate roles.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　蓝色用于浏览，绿色申请入口跟随选择，提交前显示对应条件。

**Same action · 同一步操作**　`Everyday Plus` → `Plus selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Plan
Everyday Plus
Minimum balance
$500
Everyday
No minimum balance
Everyday Plus
Minimum balance · $500
Everyday
Everyday Plus
Everyday Plus selected · Review $500 minimum
Review account minimum
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/chase/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/chase-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L12)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A visitor comparing fictional accounts wants to check the selected minimum before proceeding.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#chase`

Reset before each trial. Keep the steps within a trial together. Open **Account terms** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Account terms**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　查看基础账户门槛，切到 Plus，核对条件，再切回无需最低额的选项。

`Review account minimum` → `Everyday Plus` → `Everyday`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L10)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Keep the green application entry with its selected terms. Browsing another offer in the blue navigation must trigger a fresh terms check.

申请紧跟所选条款，换产品后重新核对。

Align conditions across options and place a single application step after selection.

**Trade-off · 取舍**　Repeating the strongest action beside every condition interrupts comparison.

**Check in your project · 项目验收**　Change the chosen account and verify the next step names the new option and its conditions.

**Study prompt · 用户验证**　For subscription tiers keep conditions bound to the plan. Ask which selection carries a minimum without suggesting enrollment.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Binance](https://github.com/Billy775326/frontend-md/wiki/Example-binance) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-chase) · [Coinbase →](https://github.com/Billy775326/frontend-md/wiki/Example-coinbase)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/chase.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L685) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-chase)
