[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# Tesla · 车辆配置续选

**Resume a vehicle configuration**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/tesla/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1061) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L69)

## DESIGN.md

**Visual reference · 视觉参考**　A full-viewport showroom image and sparse interface keep focus on one configuration step.

The main task comes first. **Configuration** follows below. 主任务在上，相关资料在页面下方。

[![Tesla · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/tesla/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L115)

**UX.md**　`Review selections` → `Cabin · Five seats`　·　Undo / 返回　`Close receipt`

Keep a compact build receipt within reach of the paint step. Refresh only the changed finish on confirmation and retain seating and range. 选漆时可以随时核对配置单，确认后只更新车漆，座位和续航保持原选项。

[![Tesla · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/tesla-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#tesla`

`Edit finish` → `Finish options`

Reset the UX version before trying the second image. **UX.md**　`Review selections` → `Cabin · Five seats`　·　Undo / 返回　`Close receipt`

切换到第二版并重置，再按上面的操作复现右图。打开 **Configuration**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Anchor a compact summary beside the next step. Provide direct links back to earlier choices without restarting.

全屏展台固定简短摘要，回到首步修改后保留兼容的后续选择。

**Trade-off · 取舍**　A single forward-only sequence makes late corrections expensive.

**Check in your project · 项目验收**　Return to the first choice from review, change it and verify compatible later options survive.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/tesla.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Renault](https://github.com/Billy775326/frontend-md/wiki/Example-renault) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)
