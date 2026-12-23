[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Mixpanel · 漏斗流失分析

**Investigate funnel drop-off**

浅色刻度对齐漏斗步骤，切换人群后同步核对分母与时间窗。

## 1. Before · 模拟反例

Percentage without population · 百分比缺少人数与口径

![Mixpanel · Percentage without population](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-before.png)

## 2. Layout · 界面设计

Fine pale rules and restrained gray pills support a sequence of analytical decisions.

Put cohort controls over aligned funnel steps. Selecting a drop reveals its denominator and time window.

![Mixpanel · Returning](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Returning` → `96 / 120`

![Mixpanel · 96 / 120](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mixpanel-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　An isolated percentage card hides the population being counted.

**Check in your project · 项目验收**　Change cohorts and verify both numerator and denominator refresh before comparison.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/mixpanel.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
