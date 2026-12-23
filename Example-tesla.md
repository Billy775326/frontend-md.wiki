[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# Tesla · 车辆配置续选

**Resume a vehicle configuration**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tesla-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/tesla/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L69)

[![Tesla · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png)

**Visual reference · 视觉参考**　A full-viewport showroom image and sparse interface keep focus on one configuration step.

## DESIGN.md + UX.md

Keep a compact build receipt within reach of the paint step. Refresh only the changed finish on confirmation and retain seating and range. 选漆时可以随时核对配置单，确认后只更新车漆，座位和续航保持原选项。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/tesla-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/tesla/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L115)

[![Tesla · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#tesla`

Choose a version and reset before each action. Open **Configuration** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Configuration**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Anchor a compact summary beside the next step. Provide direct links back to earlier choices without restarting.

全屏展台固定简短摘要，回到首步修改后保留兼容的后续选择。

**Trade-off · 取舍**　A single forward-only sequence makes late corrections expensive.

**Check in your project · 项目验收**　Return to the first choice from review, change it and verify compatible later options survive.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/tesla.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1061) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Renault](https://github.com/Billy775326/frontend-md/wiki/Example-renault) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)
