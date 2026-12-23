[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Svelte · 交互式编程教程

**Learn through a live example**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/svelte/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L301) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L169)

## DESIGN.md

**Visual reference · 视觉参考**　Serif prose, sans controls and burnt-orange links distinguish instruction from interaction.

The main task comes first. **Lesson plan** follows below. 主任务在上，相关资料在页面下方。

[![Svelte · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/svelte/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L219)

**UX.md**　`Preview default greeting` → `Starter · Good morning`　·　Undo / 返回　`Recover my greeting`

Allow the greeting exercise to load its own starting value without touching the counter. Reverse that action to recover the learner’s text. 问候语单独预览初始值，再切回自己的内容，重置计数器不影响该练习。

[![Svelte · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/svelte-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#svelte`

`Reset counter` → `Count · 0`

Reset the UX version before trying the second image. **UX.md**　`Preview default greeting` → `Starter · Good morning`　·　Undo / 返回　`Recover my greeting`

切换到第二版并重置，再按上面的操作复现右图。打开 **Lesson plan**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Place each runnable example after the relevant paragraph. Keep reset local to that exercise.

衬线正文穿插可运行示例，每道练习单独重置，保留其他试验。

**Trade-off · 取舍**　A single reset for the lesson would erase unrelated experiments.

**Check in your project · 项目验收**　Edit two examples and reset the first. The second still contains the learner's changes.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/svelte.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Superhuman](https://github.com/Billy775326/frontend-md/wiki/Example-superhuman) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Tailwind CSS →](https://github.com/Billy775326/frontend-md/wiki/Example-tailwindcss)
