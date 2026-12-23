[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce)

# mydealz · 优惠有效性核对

**Check whether an offer still applies**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mydealz/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L797) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/commerce.js#L24)

## DESIGN.md

**Visual reference · 视觉参考**　A dense white card feed and recurring green cues support scanning many short-lived offers.

The main task comes first. **Offer terms** follows below. 主任务在上，相关资料在页面下方。

[![mydealz · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/commerce/mydealz/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/commerce.js#L42)

**UX.md**　`Check eligibility` → `Membership required`　·　Undo / 返回　`Hide eligibility`

Separate historic votes from current eligibility. Keep the conditions readable after expiry and remove any suggestion of redemption. 把历史票数和当前资格分开，过期后保留条件和评价，移除可兑换暗示。

[![mydealz · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mydealz-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mydealz`

`Expire offer` → `Offer ended`

Reset the UX version before trying the second image. **UX.md**　`Check eligibility` → `Membership required`　·　Undo / 返回　`Hide eligibility`

切换到第二版并重置，再按上面的操作复现右图。打开 **Offer terms**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep merchant, conditions and expiry on the card. Separate community opinion from verified availability.

白色信息卡分开展示热度和有效性，过期保留评价并移除兑换入口。

**Trade-off · 取舍**　A vote count alone can make an expired offer look current.

**Check in your project · 项目验收**　Expire a popular offer and verify its vote history remains while the redemption action disappears.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/commerce/mydealz.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Meta](https://github.com/Billy775326/frontend-md/wiki/Example-meta) · [E-commerce & Retail · 电商与零售](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce) · [Nike →](https://github.com/Billy775326/frontend-md/wiki/Example-nike)
