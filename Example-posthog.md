[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# PostHog · 会话回放定位

**Link a replay to an event**

暖色边栏承载事件说明，定位错误后从原时间继续回放。

## 1. Before · 模拟反例

An event opens outside playback · 查看事件脱离回放位置

![PostHog · An event opens outside playback](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-before.png)

## 2. Layout · 界面设计

A cream documentation surface and playful marginal illustrations invite exploration.

Keep illustration outside the replay. Link timeline markers to an event list with precise times.

![PostHog · Inspect error](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Inspect error` → `00:42 paused`

![PostHog · 00:42 paused](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/posthog-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A separate event browser breaks playback context.

**Check in your project · 项目验收**　Select a recorded error, inspect its properties and resume from the same timestamp.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/posthog.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
