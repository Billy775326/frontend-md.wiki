[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Claude · 长文协作修改

**Revise a long draft**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/claude/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L29) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L19)

## DESIGN.md

**Visual reference · 视觉参考**　Cream and serif headings favor reading. Coral stands out against the darker embedded examples.

The main task comes first. **Editorial brief** follows below. 主任务在上，相关资料在页面下方。

[![Claude · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/claude/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L36)

**UX.md**　`Read revised paragraph` → `Reading preview`　·　Undo / 返回　`Show revision marks`

Give the editor a clean reading pass between reviewing the diff and accepting it. Protect both surrounding sentences and keep undo within the passage. 在原段落里切换修订标记和连读预览。通读不等于采纳，采纳后仍可撤回。

[![Claude · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#claude`

`Accept revision` → `Revision accepted`

Reset the UX version before trying the second image. **UX.md**　`Read revised paragraph` → `Reading preview`　·　Undo / 返回　`Show revision marks`

切换到第二版并重置，再按上面的操作复现右图。打开 **Editorial brief**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep prose in a single column and reveal a before-and-after view for a selected passage. Reserve coral for accepting the revision.

暖白正文保留阅读节奏，选中段落再比较修改，珊瑚色只强调采纳。

**Trade-off · 取舍**　An accept button on every paragraph distracts from the argument.

**Check in your project · 项目验收**　Reject the second suggestion and verify the first accepted change survives and the cursor returns to the passage.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/claude.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Character.AI](https://github.com/Billy775326/frontend-md/wiki/Example-character) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Cohere →](https://github.com/Billy775326/frontend-md/wiki/Example-cohere)
