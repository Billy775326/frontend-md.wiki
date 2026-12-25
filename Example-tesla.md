**Tesla · 车辆配置续选**

**Resume a vehicle configuration**　Keep a compact build receipt within reach of the paint step. Refresh only the changed finish on confirmation and retain seating and range. 选漆时可以随时核对配置单，确认后只更新车漆，座位和续航保持原选项。

[Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　改成红色车漆，保留原先的座位和续航选择。哪些后续步骤需要重选？

<a name="example-tesla"></a>

**Same action · 同一步操作**　`Edit finish` → `Finish options`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png" width="49%" align="top" alt="Tesla · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png" width="49%" align="top" alt="Tesla · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png" width="100%" align="top" alt="Tesla · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png" width="100%" align="top" alt="Tesla · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-tesla)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Review your build**
>
> Review an exterior change while keeping the rest of your build.

**Base example · 基础示例**　`Edit finish` → `Finish options`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Touring
Long range
Five seats
Graphite
Finish options
Use red
Keep graphite
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/tesla/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tesla-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L69)

**Visual reference · 视觉参考**　A full-viewport showroom image and sparse interface keep focus on one configuration step.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　全屏展台固定简短摘要，回到首步修改后保留兼容的后续选择。

**Same action · 同一步操作**　`Edit finish` → `Finish options`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Range
Long range
Cabin
Five seats
Editing
Finish
Touring
Long range
Five seats
Graphite
Finish options
Use red
Keep graphite
Review selections
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/tesla/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tesla-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L115)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A shopper revisiting paint wants to retain the compatible cabin and range choices.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#tesla`

Reset before each trial. Keep the steps within a trial together. Open **Configuration** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Configuration**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　回到外观步骤，查看配置单，选红色，再核对座位和续航版本。

`Edit finish` → `Review selections` → `Use red`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/automotive.js#L55)

**Separate trial · 重置后另试**

**UX.md**　`Review selections` → `Cabin · Five seats`　·　Undo / 返回　`Close receipt`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Touring
Long range
Five seats
Graphite
Edit finish
Close receipt
Touring · Long range
Cabin · Five seats
Paint · Graphite
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Persistent summary · 常驻摘要](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/topbar.md)　Let the compact summary reopen a completed step without leaving the vehicle stage. At checkout, recheck any dependent options that changed price.

摘要返回已选步骤，进入结算前复核受影响的价格。

Anchor a compact summary beside the next step. Provide direct links back to earlier choices without restarting.

**Trade-off · 取舍**　A single forward-only sequence makes late corrections expensive.

**Check in your project · 项目验收**　Return to the first choice from review, change it and verify compatible later options survive.

**Study prompt · 用户验证**　For custom hardware retain compatible options when a finish changes. Check which subsequent selections were lost.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Renault](https://github.com/Billy775326/frontend-md/wiki/Example-renault) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#user-content-example-tesla)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/tesla.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1061) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-tesla)
