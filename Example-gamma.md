[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Gamma · 演示内容编排

**Reorder presentation sections**

**给参与者的任务**　把发布章节提前，同时让时间线仍在该章第二页。恢复原顺序后它在哪里？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A presenter moving a section needs its Timeline slide to remain second inside that section.

**体验目标**　渐变章节配大纲和预览，键盘整体移动章节时保留子页顺序。

Both images show the result of **Move section up**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Product story**
>
> Arrange a short presentation for the launch review.

**Base example · 基础示例**　`Move section up` → `02 · Market`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
01 · Launch
02 · Market
Overview
Timeline · selected
Team
Move section down
Timeline
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gamma-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/gamma/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L39)

[![Gamma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design.png)

**Visual reference · 视觉参考**　A progression of sky gradients and rounded headings reinforces a sequence of sections.

## DESIGN.md + UX.md

Show the selected page’s outline address outside the gradient preview. Recompute the parent section number after a move and keep the page order. 在预览上方标明选中页路径，章节移动后只更新父级编号，子页次序保持。

**Same action · 同一步操作**　`Move section up` → `02 · Market`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Locate Timeline
01 · Launch
02 · Market
Overview
Timeline · selected
Team
Move section down
Timeline
Launch
Overview
Timeline
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gamma-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gamma/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L50)

[![Gamma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gamma-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#gamma`

Reset before each trial. Keep the steps within a trial together. Open **Speaker notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Speaker notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先定位时间线，再上移整章并还原，观察章序改变而页序不变。

`Locate Timeline` → `Move section up` → `Move section down`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L27)

**Separate trial · 重置后另试**

**UX.md**　`Locate Timeline` → `02 / Launch / 02`　·　Undo / 返回　`Hide location`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide location
02 / Launch / 02 · Timeline
01 · Market
02 · Launch
Overview
Timeline · selected
Team
Move section up
Timeline
~~~

</details>

## Review · 设计评审

Provide an outline next to the slide preview. Move a section together with its child slides using keyboard controls.

**Trade-off · 取舍**　Thumbnail-only dragging makes section boundaries hard to preserve.

**Check in your project · 项目验收**　Move a three-slide section and verify its internal order and selected slide remain intact.

**Study prompt · 用户验证**　For course modules preserve lesson order when moving units. Ask where the learner will find Timeline after the move.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/gamma.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L509) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[← Cal.com](https://github.com/Billy775326/frontend-md/wiki/Example-cal) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [GitBook →](https://github.com/Billy775326/frontend-md/wiki/Example-gitbook)
