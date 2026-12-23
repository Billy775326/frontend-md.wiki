[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Linear · 连续审阅监测计划

**Review successive monitoring plans**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Monitoring tasks**
>
> Review mobile monitoring plans without leaving the task queue.

**Base example · 基础示例**　`Mobile support answers` → `#3 · Complete`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Mobile search visibility
Mobile support answers
2 results · Mobile
#3 · Complete
North / Atlas
8 / 8 · 09:21 UTC
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/linear.app-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/linear.app/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L80)

[![Linear · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design.png)

**Visual reference · 视觉参考**　The [Linear visual reference](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/linear.app/DESIGN.md) describes dark surfaces, thin dividers and restrained lavender emphasis. The reference covers marketing pages. The split view and its keyboard behavior are decisions for this example.

## DESIGN.md + UX.md

Move between the two selected plans without leaving the split view. Recalculate remaining questions from the active result and retain the mobile scope. 在常驻详情中核对剩余问题，切换任务时更新对应计划和题数，保留移动端范围。

**UX.md**　`Inspect question plan` → `Orion · 8 pending`　·　Undo / 返回　`Hide plan`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Mobile search visibility
Mobile support answers
2 results · Mobile
#2 · Running
Cedar / Orion
4 / 12 · 09:36 UTC
Hide plan
Orion · 8 pending
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/linear.app-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/linear.app/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L97)

[![Linear · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/linear.app-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#linear.app`

Choose a version and reset before each action. Open **Plan settings** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Plan settings**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the selected plan beside a compact task list.

深灰列表配常驻详情，连续审阅时切换选中项，过滤后同步更新计划。

**Trade-off · 取舍**　A wide comparison grid would reduce the room for reading a plan. For side-by-side run comparisons, choose the table profile instead. A dark theme alone does not justify a split view.

**Check in your project · 项目验收**　Move between two tasks without dismissing a layer. Filter the current task away and verify that the previous plan and its actions disappear. Repeat at narrow width and confirm focus returns.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/linear.app.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L533) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Intercom](https://github.com/Billy775326/frontend-md/wiki/Example-intercom) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Loom →](https://github.com/Billy775326/frontend-md/wiki/Example-loom)
