[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# BMW · 车型配置级别对比

**Compare vehicle trims**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/bmw-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/bmw/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L1)

[![BMW · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/bmw-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#bmw`

Choose a version and reset before each action. Open **Vehicle guide** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Vehicle guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pin two trims over aligned features and switch to differences only. Preserve the chosen engine variant.

浅色目录固定两款配置，切换只看差异不重置动力选择。

**Trade-off · 取舍**　Alternating promotional pages require memorizing equipment lists.

**Check in your project · 项目验收**　Toggle differences twice and verify both trims and powertrain remain selected.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/bmw.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1013) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [BMW M →](https://github.com/Billy775326/frontend-md/wiki/Example-bmw-m)
