**Tailwind CSS · 响应式样式调试**

**Inspect a responsive utility**　Show a breakpoint ruler with the active utility. Moving the specimen across md must change both the rule and column count. 在网格上方标出断点和当前宽度，跨过 md 时核对生效类名和列数。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　组件从手机宽度拉到平板宽度后为什么多出两列？离切换点还有多远？

<a name="example-tailwindcss"></a>

**Same action · 同一步操作**　`Wide · 840 px` → `Three columns`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png" width="49%" align="top" alt="Tailwind CSS · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png" width="49%" align="top" alt="Tailwind CSS · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design.png" width="100%" align="top" alt="Tailwind CSS · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tailwindcss-design-ux.png" width="100%" align="top" alt="Tailwind CSS · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-tailwindcss)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Responsive grid**
>
> Preview the same grid on either side of a breakpoint.

**Base example · 基础示例**　`Wide · 840 px` → `Three columns`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Small · 360 px
Wide · 840 px
md:grid-cols-3   /* active */
01
02
03
Three columns · md
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/tailwindcss/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tailwindcss-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L183)

**Visual reference · 视觉参考**　Faint drafting lines and monospaced utility names link layout geometry to code.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　网格对照等宽类名，拖动宽度时同步标出断点和生效规则。

**Same action · 同一步操作**　`Wide · 840 px` → `Three columns`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Preview width
840 / 1024
px · md starts at 768
Measure breakpoint
md · 768 px
Small · 360 px
Wide · 840 px
md:grid-cols-3   /* active */
01
02
03
Three columns · md
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/tailwindcss/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tailwindcss-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L230)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A layout author wants to predict exactly when one column becomes three.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#tailwindcss`

Reset before each trial. Keep the steps within a trial together. Open **Style rules** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Style rules**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　查看小屏离断点还有多远，转到宽屏，核对类名和断点差再缩回。

`Measure breakpoint` → `Wide · 840 px` → `Small · 360 px`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L150)

**Separate trial · 重置后另试**

**UX.md**　`Measure breakpoint` → `408 px below md`　·　Undo / 返回　`Hide measurements`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide measurements
md · 768 px
Preview width
408 px below md
Small · 360 px
Wide · 840 px
grid-cols-1   /* active */
01
02
03
One column · base
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Canvas tools · 画布工具](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/canvas.md)　Pair drag with a numeric width near the monospace rule list. At a breakpoint, distinguish the active rule from other matching classes.

拖动和数值输入并存，边界处标明实际生效规则。

Let users select a class and resize the specimen. Highlight the active breakpoint and corresponding rule together.

**Trade-off · 取舍**　Static swatches cannot show when a class takes effect.

**Check in your project · 项目验收**　Cross one breakpoint in both directions and verify the active rule tracks the rendered property.

**Study prompt · 用户验证**　For container queries substitute component width for viewport width. Ask which rule wins at exactly 768 px.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Svelte](https://github.com/Billy775326/frontend-md/wiki/Example-svelte) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-tailwindcss) · [Vercel →](https://github.com/Billy775326/frontend-md/wiki/Example-vercel)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/tailwindcss.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L309) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

[↑ Compare · 返回对照图](#user-content-example-tailwindcss)
