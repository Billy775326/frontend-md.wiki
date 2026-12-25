**mydealz · 优惠有效性核对**

**Check whether an offer still applies**　Separate historic votes from current eligibility. Keep the conditions readable after expiry and remove any suggestion of redemption. 把历史票数和当前资格分开，过期后保留条件和评价，移除可兑换暗示。

[E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　一条热门优惠已经过期。有很多人投票是否意味着你仍然能用兑换码？

<a name="example-mydealz"></a>

**Same action · 同一步操作**　`Expire offer` → `Offer ended`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png" width="49%" align="top" alt="mydealz · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png" width="49%" align="top" alt="mydealz · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png" width="100%" align="top" alt="mydealz · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png" width="100%" align="top" alt="mydealz · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mydealz)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Community offers**
>
> Review the conditions of a community offer for a portable display.

**Base example · 基础示例**　`Expire offer` → `Offer ended`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio Mini
482 votes
Pixel Market
Portable screen · $80
Offer ended · Code unavailable
View active offer
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mydealz/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mydealz-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L24)

**Visual reference · 视觉参考**　A dense white card feed and recurring green cues support scanning many short-lived offers.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白色信息卡分开展示热度和有效性，过期保留评价并移除兑换入口。

**Same action · 同一步操作**　`Expire offer` → `Offer ended`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Interest
482 votes
Redemption
Closed
Studio Mini
482 votes
Pixel Market
Portable screen · $80
Offer ended · Code unavailable
View active offer
Check eligibility
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/mydealz/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mydealz-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L42)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A bargain hunter needs to distinguish community interest from a currently usable promotion.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mydealz`

Reset before each trial. Keep the steps within a trial together. Open **Offer terms** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Offer terms**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先核对会员要求，让优惠过期，再回到有效状态复核可用性。

`Check eligibility` → `Expire offer` → `View active offer`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/commerce.js#L18)

**Separate trial · 重置后另试**

**UX.md**　`Check eligibility` → `Membership required`　·　Undo / 返回　`Hide eligibility`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio Mini
482 votes
Pixel Market
Portable screen · $80
Members only · While supplies last
Expire offer
Hide eligibility
Membership required
482 votes reflect interest only.
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Live updates · 实时变化](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/live.md)　Give expiry a separate line from the heat score. Renewed terms warrant a new offer link so comments on the old price remain intelligible.

热度独立于有效期，新条款另开优惠入口。

Keep merchant, conditions and expiry on the card. Separate community opinion from verified availability.

**Trade-off · 取舍**　A vote count alone can make an expired offer look current.

**Check in your project · 项目验收**　Expire a popular offer and verify its vote history remains while the redemption action disappears.

**Study prompt · 用户验证**　For event listings keep past ratings separate from ticket availability. Count attempts to redeem an expired code.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Meta](https://github.com/Billy775326/frontend-md/wiki/Example-meta) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#user-content-example-mydealz) · [Nike →](https://github.com/Billy775326/frontend-md/wiki/Example-nike)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/mydealz.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L797) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-mydealz)
