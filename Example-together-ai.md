[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Together AI · 推理资源估算

**Estimate inference capacity**

**给参与者的任务**　负责人问增加并发后每小时能多处理多少请求。请说明你使用的基准和单位。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A capacity planner wants to compare two concurrency levels without confusing minute and hour rates.

**体验目标**　深色区介绍能力，浅色区并排显示负载假设和估算值，保留基线与单位。

Both images show the result of **Double concurrency**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Capacity planner**
>
> Estimate the effect of adding workers to a sample inference queue.

**Base example · 基础示例**　`Double concurrency` → `16 workers`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Baseline · estimate
8 workers
80 requests / min
Scenario · estimate
16 workers
160 requests / min
Reset scenario
Assumption · 10 requests per worker per minute
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/together.ai-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/together.ai/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L204)

[![Together AI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design.png)

**Visual reference · 视觉参考**　Dark introductory bands with a multicolor accent alternate with lighter detail surfaces.

## DESIGN.md + UX.md

Show the assumptions behind capacity alongside comparable time units. Recompute both estimates on every concurrency change. 切换分钟与小时口径，基线和方案一起换算。调整并发时只改变方案。

**Same action · 同一步操作**　`Double concurrency` → `16 workers`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Baseline
80 per minute
Scenario
160 per minute
Use hourly rates
Estimates exclude startup and network overhead
Baseline · estimate
8 workers
80 requests / min
Scenario · estimate
16 workers
160 requests / min
Reset scenario
Assumption · 10 requests per worker per minute
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/together.ai-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/together.ai/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L316)

[![Together AI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#together.ai`

Reset before each trial. Keep the steps within a trial together. Open **Workload** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Workload**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　加倍并发，切为小时吞吐量，再重置场景并观察基线。

`Double concurrency` → `Use hourly rates` → `Reset scenario`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L182)

**Separate trial · 重置后另试**

**UX.md**　`Use hourly rates` → `4,800 requests / h`　·　Undo / 返回　`Use minute rates`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Use minute rates
Estimates exclude startup and network overhead
Baseline · estimate
8 workers
4,800 requests / h
Scenario · estimate
8 workers
4,800 requests / h
Double concurrency
Assumption · 600 requests per worker per hour
~~~

</details>

## Review · 设计评审

Move workload assumptions and estimated throughput into the same light panel. Label units and preserve a baseline for comparison.

**Trade-off · 取舍**　A prominent headline estimate without its assumptions can be mistaken for measured performance.

**Check in your project · 项目验收**　Double concurrency and compare estimates. Both versions retain their assumptions, units and estimated status.

**Study prompt · 用户验证**　For warehouse staffing expose shift length. Reject a comparison if a participant attributes a unit change to an increase in capacity.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/together.ai.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L165) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Runway](https://github.com/Billy775326/frontend-md/wiki/Example-runwayml) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [v0 →](https://github.com/Billy775326/frontend-md/wiki/Example-v0)
