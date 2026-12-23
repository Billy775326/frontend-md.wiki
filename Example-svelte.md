[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Svelte · 交互式编程教程

**Learn through a live example**

**给参与者的任务**　把计数示例恢复到起点，但保留自己写的问候语。你能说明两段练习各自处于什么状态吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A learner wants to reset the counter example without resetting a separate greeting experiment.

**体验目标**　衬线正文穿插可运行示例，每道练习单独重置，保留其他试验。

Both images show the result of **Reset counter**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **A lesson in state**
>
> Experiment with examples that keep independent local state.

**Base example · 基础示例**　`Reset counter` → `Count · 0`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Each example has its own starting point.
Count · 0
let count = 0
Restore local edits
Greeting
Your second exercise · Good morning
Independent draft
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/svelte-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/svelte/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L169)

[![Svelte · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png)

**Visual reference · 视觉参考**　Serif prose, sans controls and burnt-orange links distinguish instruction from interaction.

## DESIGN.md + UX.md

Allow the greeting exercise to load its own starting value without touching the counter. Reverse that action to recover the learner’s text. 问候语单独预览初始值，再切回自己的内容，重置计数器不影响该练习。

**Same action · 同一步操作**　`Reset counter` → `Count · 0`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Reset scope
Counter
Greeting
Independent draft
Each example has its own starting point.
Count · 0
let count = 0
Restore local edits
Greeting
Your second exercise · Good morning
Independent draft
Preview default greeting
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/svelte-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/svelte/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L219)

[![Svelte · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#svelte`

Reset before each trial. Keep the steps within a trial together. Open **Lesson plan** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Lesson plan**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　恢复计数器初值，预览问候语默认值，再找回自己的问候语和计数。

`Reset counter` → `Preview default greeting` → `Recover my greeting` → `Restore local edits`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L136)

**Separate trial · 重置后另试**

**UX.md**　`Preview default greeting` → `Starter · Good morning`　·　Undo / 返回　`Recover my greeting`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Each example has its own starting point.
Count · 7
let count = 7
Reset counter
Greeting
Starter · Good morning
Independent draft
Recover my greeting
~~~

</details>

## Review · 设计评审

Place each runnable example after the relevant paragraph. Keep reset local to that exercise.

**Trade-off · 取舍**　A single reset for the lesson would erase unrelated experiments.

**Check in your project · 项目验收**　Edit two examples and reset the first. The second still contains the learner's changes.

**Study prompt · 用户验证**　For a notebook reset cells by ID. Compare the untouched cell byte for byte before and after reset.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/svelte.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L301) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Superhuman](https://github.com/Billy775326/frontend-md/wiki/Example-superhuman) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Tailwind CSS →](https://github.com/Billy775326/frontend-md/wiki/Example-tailwindcss)
