[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Sentry · 重复异常分诊

**Prioritize recurring errors**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sentry/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L461) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L186)

## DESIGN.md

**Visual reference · 视觉参考**　Midnight violet and sharp lime create a strong focal contrast.

The main task comes first. **Tracking window** follows below. 主任务在上，相关资料在页面下方。

[![Sentry · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Tracking window nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Tracking window。无匹配时可清除条件，恢复原列表。

[![Sentry · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sentry-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sentry`

`Sort by users` → `Most users first`

Open **Tracking window** and press Esc to return. In the UX version, inspect **Period** alongside your work. Try **Focus** to hide the panel.

打开 **Tracking window**，按 Esc 返回。切到第二版，可在工作区旁核对 **Period**，再点 **Focus** 收起资料区。

## Review · 设计评审

Use emphasis for the active error group. Keep affected users and event counts in separate columns with a sample stack below.

紫色背景突出当前异常组，事件数和影响人数分列，排序保留堆栈归属。

**Trade-off · 取舍**　Ranking by raw event count alone can bury broad impact.

**Check in your project · 项目验收**　Sort by affected users and verify the selected stack remains tied to the group.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/sentry.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Sanity](https://github.com/Billy775326/frontend-md/wiki/Example-sanity) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Snowflake →](https://github.com/Billy775326/frontend-md/wiki/Example-snowflake)
