[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# BMW · 车型配置级别对比

**Compare vehicle trims**

**给参与者的任务**　只看两种电动车配置的差别，再用毫米核对。哪些共同配置仍然保留？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A shopper comparing two electric trims wants only differing equipment in a familiar unit.

**体验目标**　浅色目录固定两款配置，切换只看差异不重置动力选择。

Both images show the result of **Differences only**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Compare trims**
>
> Compare two electric trims for a five-seat touring vehicle.

**Base example · 基础示例**　`Differences only` → `1 difference`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Touring / Electric
Show all equipment
Equipment | Core | Sport
Wheels | 18 in | 20 in
1 difference · Both electric trims selected
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/bmw/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L1)

[![BMW · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design.png)

**Visual reference · 视觉参考**　Cream-tinted surfaces and measured corporate blue support an orderly catalogue.

## DESIGN.md + UX.md

Give wheel sizes a shared unit switch above the comparison. Preserve the powertrain and both trims across filtering. 两列同步换算轮径，只看差异时保留单位和两款电动车型。

**Same action · 同一步操作**　`Differences only` → `1 difference`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Core
18 in
Sport
20 in
Use millimetres
Wheel diameter · Core / Sport
Touring / Electric
Show all equipment
Equipment | Core | Sport
Wheels | 18 in | 20 in
1 difference · Both electric trims selected
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bmw/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L1)

[![BMW · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bmw`

Reset before each trial. Keep the steps within a trial together. Open **Vehicle guide** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Vehicle guide**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切换毫米，筛到差异项，回到全表后核对动力选择。

`Use millimetres` → `Differences only` → `Show all equipment`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/automotive.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Use millimetres` → `457.2 mm`　·　Undo / 返回　`Use inches`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Use inches
Wheel diameter · Core / Sport
Touring / Electric
Differences only
Equipment | Core | Sport
Drive | Electric | Electric
Wheels | 457.2 mm | 508 mm
Seats | 5 | 5
3 items · Two electric trims
~~~

</details>

## Review · 设计评审

Pin two trims over aligned features and switch to differences only. Preserve the chosen engine variant.

**Trade-off · 取舍**　Alternating promotional pages require memorizing equipment lists.

**Check in your project · 项目验收**　Toggle differences twice and verify both trims and powertrain remain selected.

**Study prompt · 用户验证**　For equipment catalogs normalize units before detecting differences. Ask which feature changed between trims.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/bmw.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1013) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [BMW M →](https://github.com/Billy775326/frontend-md/wiki/Example-bmw-m)
