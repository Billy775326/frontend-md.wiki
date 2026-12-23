[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Mixpanel · 漏斗流失分析

**Investigate funnel drop-off**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mixpanel/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L397) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L95)

## DESIGN.md

**Visual reference · 视觉参考**　Fine pale rules and restrained gray pills support a sequence of analytical decisions.

The main task comes first. **Funnel definition** follows below. 主任务在上，相关资料在页面下方。

[![Mixpanel · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/mixpanel/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L115)

**UX.md**　`Show drop-offs` → `240 before start`　·　Undo / 返回　`Hide drop-offs`

Show loss at each transition alongside overall conversion. Recalculate drop-offs from the selected cohort within the same seven days. 按漏斗相邻步骤计算流失人数，切换访客群后分母和流失值一起变化。

[![Mixpanel · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mixpanel`

`Returning` → `96 / 120`

Reset the UX version before trying the second image. **UX.md**　`Show drop-offs` → `240 before start`　·　Undo / 返回　`Hide drop-offs`

切换到第二版并重置，再按上面的操作复现右图。打开 **Funnel definition**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Put cohort controls over aligned funnel steps. Selecting a drop reveals its denominator and time window.

浅色刻度对齐漏斗步骤，切换人群后同步核对分母与时间窗。

**Trade-off · 取舍**　An isolated percentage card hides the population being counted.

**Check in your project · 项目验收**　Change cohorts and verify both numerator and denominator refresh before comparison.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mixpanel.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← HashiCorp](https://github.com/Billy775326/frontend-md/wiki/Example-hashicorp) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [MongoDB →](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb)
