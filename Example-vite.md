[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Vite · 构建耗时分析

**Identify a slow build step**

**给参与者的任务**　要优化构建用时，先查哪个插件？说明它花了多少毫秒，约占全程多少。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A performance engineer must identify the dominant plugin by share and verify its absolute cost.

**体验目标**　暗色分格按统一刻度展示耗时，键盘选中分段后核对插件与明细。

Both images show the result of **Inspect transform**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Build breakdown**
>
> Find which build phase accounts for most of the elapsed time.

**Base example · 基础示例**　`Inspect transform` → `plugin: styles`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Resolve
82 ms
Transform
420 ms
Emit
48 ms
Hide plugin
plugin: styles
stage: transform
elapsed: 420 ms
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vite-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/vite/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L209)

[![Vite · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design.png)

**Visual reference · 视觉参考**　Violet emphasis and hairline cells divide a dark canvas into measurable sections.

## DESIGN.md + UX.md

Normalize each build stage against total build time. Let developers inspect the longest stage without losing the relative cost. 以总构建耗时为分母换算各段占比，打开插件明细时保留比例。

**Same action · 同一步操作**　`Inspect transform` → `plugin: styles`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Show time shares
Resolve
82 ms
Transform
420 ms
Emit
48 ms
Hide plugin
plugin: styles
stage: transform
elapsed: 420 ms
Resolve
82 ms
Transform
420 ms
Emit
48 ms
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/vite-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/vite/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L260)

[![Vite · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/vite-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#vite`

Reset before each trial. Keep the steps within a trial together. Open **Build inputs** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build inputs**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切换耗时占比，查看转换插件，再换回毫秒核对真实耗时。

`Show time shares` → `Inspect transform` → `Use durations`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L173)

**Separate trial · 重置后另试**

**UX.md**　`Show time shares` → `76.4%`　·　Undo / 返回　`Use durations`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Use durations
Resolve
14.9%
Transform
76.4%
Emit
8.7%
Inspect transform
~~~

</details>

## Review · 设计评审

Align timings on a shared scale. Select a segment for the plugin and elapsed time, with a textual breakdown below.

**Trade-off · 取舍**　A single animated total conceals where time was spent.

**Check in your project · 项目验收**　Select the slowest segment by keyboard and verify its plugin and duration match the breakdown.

**Study prompt · 用户验证**　For a request waterfall normalize only disjoint phases. Ask for both the plugin name and duration to catch percentage confusion.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/vite.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L325) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Vercel](https://github.com/Billy775326/frontend-md/wiki/Example-vercel) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Warp →](https://github.com/Billy775326/frontend-md/wiki/Example-warp)
