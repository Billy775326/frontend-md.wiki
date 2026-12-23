[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Mintlify · 接口文档试用

**Try an API example**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mintlify/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L549) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L107)

## DESIGN.md

**Visual reference · 视觉参考**　An atmospheric introduction transitions to dense technical documentation.

The main task comes first. **Request fields** follows below. 主任务在上，相关资料在页面下方。

[![Mintlify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/mintlify/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L123)

**UX.md**　`Limit to 10` → `10 documents`　·　Undo / 返回　`Restore 25`

Keep the request limit outside the language switch. Update the displayed parameter and active language snippet from the same value. 文档参数与代码示例共用同一数值，切换编程语言时保留已选条数。

[![Mintlify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mintlify-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mintlify`

`Python` → `client.list`

Reset the UX version before trying the second image. **UX.md**　`Limit to 10` → `10 documents`　·　Undo / 返回　`Restore 25`

切换到第二版并重置，再按上面的操作复现右图。打开 **Request fields**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep parameter definitions beside an editable example and response. Preserve inputs when changing code languages.

密集文档并列参数与示例，切换语言时保留已填参数。

**Trade-off · 取舍**　Opening a separate sandbox loses the documentation context.

**Check in your project · 项目验收**　Change the language with a custom parameter and verify the new snippet carries it across.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/mintlify.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Loom](https://github.com/Billy775326/frontend-md/wiki/Example-loom) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [monday.com →](https://github.com/Billy775326/frontend-md/wiki/Example-monday)
