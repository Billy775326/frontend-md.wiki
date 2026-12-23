[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Airtable · 记录视图切换

**Switch record views**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/airtable/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L613) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L1)

## DESIGN.md

**Visual reference · 视觉参考**　White editorial space supports dense content while bold colored cards distinguish groups.

The main task comes first. **Publication notes** follows below. 主任务在上，相关资料在页面下方。

[![Airtable · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Publication notes nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Publication notes。无匹配时可清除条件，恢复原列表。

[![Airtable · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#airtable`

`Gallery` → `Gallery view`

Open **Publication notes** and press Esc to return. In the UX version, inspect **Edition** alongside your work. Try **Focus** to hide the panel.

打开 **Publication notes**，按 Esc 返回。切到第二版，可在工作区旁核对 **Edition**，再点 **Focus** 收起资料区。

## Review · 设计评审

Use colored view selectors above a quiet grid. Keep one selected record when switching to a gallery.

色块区分视图，表格和画廊共享记录，切换后保留修改与选中项。

**Trade-off · 取舍**　Separate record copies for each view make edits look inconsistent.

**Check in your project · 项目验收**　Edit a title in the gallery and open the grid. Verify the same identity and updated title.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/airtable.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [Clay →](https://github.com/Billy775326/frontend-md/wiki/Example-clay)
