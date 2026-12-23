[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# SAP · 采购审批

**Approve a purchase request**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sap/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L581) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L162)

## DESIGN.md

**Visual reference · 视觉参考**　Restrained white panels, gray chrome and a single blue accent favor structured review.

The main task comes first. **Request details** follows below. 主任务在上，相关资料在页面下方。

[![SAP · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design.png)

## DESIGN.md + UX.md

Put the approval limit above the request. Compare the amount with the limit before opening the review. 审批额度前移到申请上方，打开审批详情前即可比较申请金额和个人权限。

[![SAP · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sap`

`Review request` → `Outside your limit`

Open **Request details** and press Esc to return. In the UX version, inspect **Department** alongside your work. Try **Focus** to hide the panel.

打开 **Request details**，按 Esc 返回。切到第二版，可在工作区旁核对 **Department**，再点 **Focus** 收起资料区。

## Review · 设计评审

Keep requester, amount and exceptions together. Enable the approval step only for an eligible reviewer.

灰白审批区集中申请人、金额和例外，超出权限时解释限制。

**Trade-off · 取舍**　Immediate approvals in the list skip the exception context.

**Check in your project · 项目验收**　Open a request outside the reviewer's scope. Explain the restriction and verify no approval is offered.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/sap.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Resend](https://github.com/Billy775326/frontend-md/wiki/Example-resend) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Slack →](https://github.com/Billy775326/frontend-md/wiki/Example-slack)
