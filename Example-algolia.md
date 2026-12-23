[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Algolia · 搜索相关性调优

**Tune search relevance**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/algolia/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L341) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L1)

## DESIGN.md

**Visual reference · 视觉参考**　Midnight bands separate query context from pale, tightly headed result sections.

The main task comes first. **Query settings** follows below. 主任务在上，相关资料在页面下方。

[![Algolia · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/algolia/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L1)

**UX.md**　`Show movement` → `No rank changes`　·　Undo / 返回　`Hide movement`

Keep the original ranks fixed and expose directional changes for all hits. A boost should reveal displaced products as well as the winner. 按原排名对齐每项变化，调权后同时看出提升项和被挤下去的结果。

[![Algolia · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/algolia-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#algolia`

`Boost title` → `Moved up 2`

Reset the UX version before trying the second image. **UX.md**　`Show movement` → `No rank changes`　·　Undo / 返回　`Hide movement`

切换到第二版并重置，再按上面的操作复现右图。打开 **Query settings**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pin a query above paired rankings. Mark moved results with their old and new ranks.

深色区固定查询，浅色双列对照排名，调权时保留原基线。

**Trade-off · 取舍**　Reordering a single list hides regressions outside the top result.

**Check in your project · 项目验收**　Change a weight twice and verify both comparisons use the same baseline query.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/algolia.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [CircleCI →](https://github.com/Billy775326/frontend-md/wiki/Example-circleci)
