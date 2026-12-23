[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Databricks · 数据血缘追溯

**Trace a dataset upstream**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/databricks/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L373) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L62)

## DESIGN.md

**Visual reference · 视觉参考**　Warm stone sections alternate with navy teal. Mono labels distinguish technical names.

The main task comes first. **Data catalogue** follows below. 主任务在上，相关资料在页面下方。

[![Databricks · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/databricks/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L67)

**UX.md**　`Show job path` → `28 → sales_daily`　·　Undo / 返回　`Hide job path`

Turn the lineage path into a versioned job trace. Preserve the original dataset revision as earlier ancestors come into view. 沿血缘逐层查任务，固定目标数据版本，返回上一层时收起更早的链路。

[![Databricks · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/databricks-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#databricks`

`Trace upstream` → `orders_raw`

Reset the UX version before trying the second image. **UX.md**　`Show job path` → `28 → sales_daily`　·　Undo / 返回　`Hide job path`

切换到第二版并重置，再按上面的操作复现右图。打开 **Data catalogue**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the selected dataset in a fixed header and let people step through upstream jobs with a path back.

暖灰分区固定数据集，等宽路径逐层追溯，返回时保留版本。

**Trade-off · 取舍**　An expanded graph of all branches overwhelms a single investigation.

**Check in your project · 项目验收**　Follow two ancestors, then step back to the same version of the intermediate dataset.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/databricks.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Composio](https://github.com/Billy775326/frontend-md/wiki/Example-composio) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Docker →](https://github.com/Billy775326/frontend-md/wiki/Example-docker)
