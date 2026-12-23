[Home](https://github.com/Billy775326/frontend-md/wiki) · [中文首页](https://github.com/Billy775326/frontend-md/wiki/Home-zh-CN) · [134 visual references · 视觉图库](https://github.com/Billy775326/frontend-md/wiki/Gallery)

# Enterprise workflows · 企业应用

Start with the person making the decision. Ten business systems and a separate access administration example each cover one workflow. 按角色选择业务流程，点击案例可就地展开两版截图。

[Administration · 系统管理](#user-content-administration) · [Field · 现场作业](#user-content-field) · [Operations · 业务后台](#user-content-operations) · [Self-service · 员工自助](#user-content-self-service)

<a name="administration"></a>

## Administration · 系统管理

- [ADMIN · Scoped access · 管理员授权与审计](https://github.com/Billy775326/frontend-md/wiki/Enterprise-admin) — Kai 需要核对东仓数量。只给他完成这项工作所需的能力，再收回权限并证明结果。

<a name="field"></a>

## Field · 现场作业

- [WMS · Short picking · 库位扫描与短拣](https://github.com/Billy775326/frontend-md/wiki/Enterprise-wms) — 订单需要八件，现场只有六件。先试相邻库位，再按货架标签登记。下一位同事还需处理什么？
- [MES · Production reporting · 工序报工](https://github.com/Billy775326/frontend-md/wiki/Enterprise-mes) — 上班次报了 48 件，其中 1 件不合格。本次合格 20 件，毛刺 2 件。记录后向交班人说明还剩多少。

<a name="operations"></a>

## Operations · 业务后台

- [ERP · Invoice matching · 采购三单匹配](https://github.com/Billy775326/frontend-md/wiki/Enterprise-erp) — 核对这张发票，找出需要补证的项目并告知相应岗位。现在账上发生了什么？
- [OA · Return for revision · 串行审批与退回](https://github.com/Billy775326/frontend-md/wiki/Enterprise-oa) — 活动申请只有报价，请让申请人补齐材料。看看现在由谁处理，财务是否已经收到待办。
- [CRM · Duplicate review · 重复线索甄别](https://github.com/Billy775326/frontend-md/wiki/Enterprise-crm) — 同一家公司来了三条线索。整理重复联系，指出保留了谁的跟进记录，谁仍是独立联系人。
- [SCM · Delay scenarios · 缺料交期推演](https://github.com/Billy775326/frontend-md/wiki/Enterprise-scm) — 试算加急运输能挽回哪张订单。向主管提交方案，并说明还有谁会晚收到货。
- [PLM · Engineering change · 物料清单版本评审](https://github.com/Billy775326/frontend-md/wiki/Enterprise-plm) — 说明支架下的紧固件改动，提交给评审人。车间接下来按哪个版本装配？
- [QMS · Incoming inspection · 来料抽检与隔离](https://github.com/Billy775326/frontend-md/wiki/Enterprise-qms) — 用第三件的读数判断这批轴该如何处理。说明 10.05 毫米和 10.08 毫米的区别。
- [BI · Drillthrough · 指标下钻与返回](https://github.com/Billy775326/frontend-md/wiki/Enterprise-bi) — 六月哪个区域的累计延迟最大？展示明细如何得到这个结果，再回到六月。

<a name="self-service"></a>

## Self-service · 员工自助

- [HRM · Leave request · 员工请假](https://github.com/Billy775326/frontend-md/wiki/Enterprise-hrm) — 本周有两天年假余额。先考虑三天，再调整到可以提交的日期。主管还没处理时剩几天？

## Offline demo · 动手试

[Download ZIP · 下载项目](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)　Open <code>enterprise/index.html</code>. Switch modes at the same step. 解压后离线打开，切换版本保留当前步骤。Reset 重置当前流程，刷新清除全部演示数据。

These are browser simulations. 仿真场景没有连接真实设备、用户账号或业务系统。权限检查与审计仅供演示。

[Specifications and references · 设计文档与参考来源](https://github.com/Billy775326/frontend-md/tree/main/enterprise)
