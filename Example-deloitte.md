[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise)

# Deloitte · 行业顾问匹配

**Find an industry specialist**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Find a specialist**
>
> Route a request to the operations team in the right region.

**Base example · 基础示例**　`Start inquiry` → `Inquiry draft`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Industry · Energy
Region · North
Service · Operations
Inquiry draft · Energy operations
Topic · Regional capacity review
Back to matches
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deloitte-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/deloitte/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L1)

[![Deloitte · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design.png)

**Visual reference · 视觉参考**　Charcoal navigation, image overlays and a restrained sans ladder separate service areas.

## DESIGN.md + UX.md

Carry the selected service path into the inquiry. Let the visitor reopen the routing summary without clearing the topic draft. 咨询草稿中可回看行业、地区和服务的分派路径，不覆盖已填主题。

**UX.md**　`Check routing` → `Energy → North`　·　Undo / 返回　`Close routing`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Close routing
Energy → North → Operations
Industry · Energy
Region · North
Service · Operations
North
Regional operations team
North office
Start inquiry
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deloitte-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/deloitte/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L1)

[![Deloitte · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deloitte-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#deloitte`

Choose a version and reset before each action. Open **Engagement** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Engagement**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Narrow by industry, service and region. Keep the chosen practice visible when opening an inquiry form.

深色导航逐层选择行业与地区，咨询表沿用已选服务，返回保留筛选。

**Trade-off · 取舍**　A global inquiry form makes people repeat the context they already selected.

**Check in your project · 项目验收**　Choose a regional practice and return from the form. The same filters and practice remain selected.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/enterprise/deloitte.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L989) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise) · [McKinsey →](https://github.com/Billy775326/frontend-md/wiki/Example-mckinsey)
