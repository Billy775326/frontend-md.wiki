[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# CircleCI · 偶发测试失败分析

**Review flaky test history**

浅灰区排列历次结果，深蓝区看日志，重试通过保留失败记录。

## 1. Before · 模拟反例

Only the last result survives · 只显示重试后的结果

![CircleCI · Only the last result survives](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-before.png)

## 2. Layout · 界面设计

Light gray bands and deep navy panels create a natural boundary between summary and diagnostics.

Line up attempts by commit and expose the selected failure output below.

![CircleCI · Run again](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Run again` → `Attempt 2 passed`

![CircleCI · Attempt 2 passed](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A single green badge for the last retry conceals earlier failures.

**Check in your project · 项目验收**　Rerun once successfully. The failed attempt and its log remain accessible.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/circleci.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
