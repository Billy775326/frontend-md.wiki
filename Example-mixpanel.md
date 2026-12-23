[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Mixpanel · 漏斗流失分析

**Investigate funnel drop-off**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Conversion funnel**
>
> Measure how many visitors finish the onboarding flow.

**Base example · 基础示例**　`Returning` → `96 / 120`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
New visitors
Returning
Last 7 days
Visited
120
Started
108
Completed
80%
96 / 120 visitors completed
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mixpanel-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mixpanel/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L95)

[![Mixpanel · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png)

**Visual reference · 视觉参考**　Fine pale rules and restrained gray pills support a sequence of analytical decisions.

## DESIGN.md + UX.md

Show loss at each transition alongside overall conversion. Recalculate drop-offs from the selected cohort within the same seven days. 按漏斗相邻步骤计算流失人数，切换访客群后分母和流失值一起变化。

**UX.md**　`Show drop-offs` → `240 before start`　·　Undo / 返回　`Hide drop-offs`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
New visitors
Returning
Last 7 days
Visited
600
Started
360
Completed
30%
180 / 600 visitors completed
Hide drop-offs
240 before start
180 before completion
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mixpanel-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/mixpanel/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L115)

[![Mixpanel · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mixpanel`

Choose a version and reset before each action. Open **Funnel definition** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Funnel definition**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Put cohort controls over aligned funnel steps. Selecting a drop reveals its denominator and time window.

浅色刻度对齐漏斗步骤，切换人群后同步核对分母与时间窗。

**Trade-off · 取舍**　An isolated percentage card hides the population being counted.

**Check in your project · 项目验收**　Change cohorts and verify both numerator and denominator refresh before comparison.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mixpanel.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L397) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← HashiCorp](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [MongoDB →](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb)
