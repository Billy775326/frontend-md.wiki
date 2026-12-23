[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# Lamborghini · 车身涂装预览

**Preview exterior finishes**

**给参与者的任务**　在同一角度和光照下看两种涂装。结束对照后车身最终选的是哪一种？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A buyer needs to isolate paint color from lighting or angle changes.

**体验目标**　暗色展台切换涂装时固定光照与视角，色板旁保留名称。

Both images show the result of **Glacier blue**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Exterior finish**
>
> Compare two finishes under the same light and camera angle.

**Base example · 基础示例**　`Glacier blue` → `Blue selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Solar gold
Glacier blue
Blue selected
Locked camera · Side profile · Studio light
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lamborghini-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/lamborghini/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L48)

[![Lamborghini · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png)

**Visual reference · 视觉参考**　A near-black stage isolates illuminated body surfaces and contours.

## DESIGN.md + UX.md

Put both finishes under the same studio light for comparison. Leave the selection and camera independent of comparison mode. 在同一机位并排看两种车漆，切换选择不会改变光照或取景。

**Same action · 同一步操作**　`Glacier blue` → `Blue selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Paint
Glacier blue
View
Side profile
Solar gold
Glacier blue
Blue selected
Locked camera · Side profile · Studio light
Compare paints
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lamborghini-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/lamborghini/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L74)

[![Lamborghini · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#lamborghini`

Reset before each trial. Keep the steps within a trial together. Open **Finish guide** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Finish guide**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　选冰川蓝，打开同角度对照，返回金色检查光照条件。

`Glacier blue` → `Compare paints` → `Solar gold` → `Single car`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/automotive.js#L37)

**Separate trial · 重置后另试**

**UX.md**　`Compare paints` → `Fixed lighting`　·　Undo / 返回　`Single car`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Single car
Fixed lighting · Side profile
Solar gold
Glacier blue
Solar gold
Glacier blue
Gold selected
~~~

</details>

## Review · 设计评审

Keep viewing angle and lighting fixed while swapping labeled finishes. Offer a text list alongside swatches.

**Trade-off · 取舍**　Moving the camera with every color change confounds finish and reflection.

**Check in your project · 项目验收**　Switch between two finishes and back. The original angle, zoom and selected label return.

**Study prompt · 用户验证**　For finish samples compare under one light source. Ask which paint was selected after closing the pair.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/lamborghini.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1045) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Ferrari](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [Renault →](https://github.com/Billy775326/frontend-md/wiki/Example-renault)
