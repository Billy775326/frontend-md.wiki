[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Miro · 白板投票主持

**Facilitate a board vote**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/miro/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L653) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L74)

## DESIGN.md

**Visual reference · 视觉参考**　Canary yellow stands out naturally from the open white workspace.

The main task comes first. **Facilitator notes** follows below. 主任务在上，相关资料在页面下方。

[![Miro · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/miro/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L72)

**UX.md**　`Vote for B` → `B · 5 votes`　·　Undo / 返回　`Withdraw vote`

Tie each ballot to the idea ID. Moving B changes only its slot, while undoing the vote returns exactly one credit. 投票绑定想法 B，移动位置不丢票，撤票时返还一次额度。

[![Miro · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#miro`

`Move idea B` → `now in slot 1`

Reset the UX version before trying the second image. **UX.md**　`Vote for B` → `B · 5 votes`　·　Undo / 返回　`Withdraw vote`

切换到第二版并重置，再按上面的操作复现右图。打开 **Facilitator notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Pin a session strip with time and remaining votes. Put vote controls on eligible objects with keyboard alternatives.

亮黄会话栏显示余票，投票绑定白板对象，移动后票数不变。

**Trade-off · 取舍**　A detached ballot of object names loses spatial meaning.

**Check in your project · 项目验收**　Move an object during voting. Its tally follows it and remaining votes stay accurate.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/miro.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Framer](https://github.com/Billy775326/frontend-md/wiki/Example-framer) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [Sketch →](https://github.com/Billy775326/frontend-md/wiki/Example-sketch)
