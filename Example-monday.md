[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# monday.com · 工作状态快速更新

**Update work status inline**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/monday/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L557) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L118)

## DESIGN.md

**Visual reference · 视觉参考**　Multiple status colors coexist with a distinct indigo action accent.

The main task comes first. **Release notes** follows below. 主任务在上，相关资料在页面下方。

[![monday.com · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Release notes nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Release notes。无匹配时可清除条件，恢复原列表。

[![monday.com · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/monday-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#monday`

`Mark ready` → `Preview · Ready`

Open **Release notes** and press Esc to return. In the UX version, inspect **Preview** alongside your work. Try **Focus** to hide the panel.

打开 **Release notes**，按 Esc 返回。切到第二版，可在工作区旁核对 **Preview**，再点 **Focus** 收起资料区。

## Review · 设计评审

Put a labeled status picker directly in the status cell. Announce the result and restore the old value on rejection.

多色状态格直接切换并显示文字，保存失败只还原对应行。

**Trade-off · 取舍**　A full editor for each routine change slows sequential updates.

**Check in your project · 项目验收**　Change two rows and reject the second. Only its previous status returns.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/monday.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Mintlify](https://github.com/Billy775326/frontend-md/wiki/Example-mintlify) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Notion →](https://github.com/Billy775326/frontend-md/wiki/Example-notion)
