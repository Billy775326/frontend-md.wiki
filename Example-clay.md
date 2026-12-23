[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Clay · 数据补全预览

**Preview data enrichment**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/clay/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L621) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L20)

## DESIGN.md

**Visual reference · 视觉参考**　Rounded headings, saturated feature cards and playful illustrations distinguish inputs on white.

The main task comes first. **Merge policy** follows below. 主任务在上，相关资料在页面下方。

[![Clay · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/clay/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L12)

**UX.md**　`Conflicts only` → `1 conflict`　·　Undo / 返回　`All fields`

Separate missing values from conflicts before applying supplier data. Focus on the conflicting city without discarding the new headcount. 用冲突筛选只看两个不同的城市，保留原城市后仍可核对补齐的人数。

[![Clay · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#clay`

`Keep original city` → `City preserved`

Reset the UX version before trying the second image. **UX.md**　`Conflicts only` → `1 conflict`　·　Undo / 返回　`All fields`

切换到第二版并重置，再按上面的操作复现右图。打开 **Merge policy**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Give each provider a distinct source card. Show proposed additions beside original values before applying them.

彩色卡标记来源，原值与候选并排，只拒绝冲突字段。

**Trade-off · 取舍**　Automatic overwrite makes conflicting sources impossible to inspect.

**Check in your project · 项目验收**　Return two conflicting values for one field and keep the original without rejecting other additions.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/clay.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Airtable](https://github.com/Billy775326/frontend-md/wiki/Example-airtable) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [Dribbble →](https://github.com/Billy775326/frontend-md/wiki/Example-dribbble)
