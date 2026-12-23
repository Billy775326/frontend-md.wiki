[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# SAP · 采购审批

**Approve a purchase request**

灰白审批区集中申请人、金额和例外，超出权限时解释限制。

## 1. Before · 模拟反例

Approval precedes context · 未见金额和权限就能点审批

![SAP · Approval precedes context](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-before.png)

## 2. Layout · 界面设计

Restrained white panels, gray chrome and a single blue accent favor structured review.

Keep requester, amount and exceptions together. Enable the approval step only for an eligible reviewer.

![SAP · Review request](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Review request` → `Outside your limit`

![SAP · Outside your limit](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sap-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Immediate approvals in the list skip the exception context.

**Check in your project · 项目验收**　Open a request outside the reviewer's scope. Explain the restriction and verify no approval is offered.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/sap.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
