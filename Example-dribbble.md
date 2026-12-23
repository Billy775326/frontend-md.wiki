[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Dribbble · 设计作品初选

**Shortlist design work**

**给参与者的任务**　再收藏一件作品，看看作者的其他设计，回来后只撤销刚才那次收藏。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A curator building a shortlist wants to check the author without losing a second saved design.

**体验目标**　白底画廊保留收藏入口，查看作者后回到原作品与选择。

Both images show the result of **Save Orbit**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Studio shortlist**
>
> Collect motion studies for a new studio identity.

**Base example · 基础示例**　`Save Orbit` → `2 saved`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Motion design
2 saved
Orbit
Remove Orbit
Sierra
Already saved
Afterglow
Arun · Identity
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dribbble-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/dribbble/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L36)

[![Dribbble · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png)

**Visual reference · 视觉参考**　A white gallery keeps art prominent. Pink directs attention to search and dark pills carry actions.

## DESIGN.md + UX.md

Let the artist credit open from the work without losing the shortlist. Keep the saved count in view during the detour. 从作品署名进入作者视图，返回时保留搜索和收藏数量。

**Same action · 同一步操作**　`Save Orbit` → `2 saved`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Saved designs
2 / 2
including Orbit
Motion design
2 saved
Orbit
Remove Orbit
Sierra
Already saved
Afterglow
Arun · Identity
View Arun
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dribbble-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/dribbble/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L26)

[![Dribbble · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#dribbble`

Reset before each trial. Keep the steps within a trial together. Open **Collection brief** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Collection brief**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　收藏 Orbit，查看 Arun 的作品集，再返回并取消这次收藏。

`Save Orbit` → `View Arun` → `Back to results` → `Remove Orbit`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L19)

**Separate trial · 重置后另试**

**UX.md**　`View Arun` → `Arun · Identity portfolio`　·　Undo / 返回　`Back to results`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Back to results
1 saved
Afterglow
Arun · Identity portfolio
~~~

</details>

## Review · 设计评审

Put a save toggle beside each work and reveal creator details on inspection. Preserve gallery position.

**Trade-off · 取舍**　Persistent contact forms per tile shrink the work being judged.

**Check in your project · 项目验收**　Save two works with a keyboard, inspect one and return to its position with both marked.

**Study prompt · 用户验证**　Transfer to mood boards with persistent selection. Ask which items were saved before visiting the author.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/dribbble.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L629) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Clay](https://github.com/Billy775326/frontend-md/wiki/Example-clay) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [Figma →](https://github.com/Billy775326/frontend-md/wiki/Example-figma)
