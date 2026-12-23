[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Cursor · 代码补丁审查

**Review a suggested patch**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cursor/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L205) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L11)

## DESIGN.md

**Visual reference · 视觉参考**　Warm cream and soft near-black type leave contrast available for code changes.

The main task comes first. **File outline** follows below. 主任务在上，相关资料在页面下方。

[![Cursor · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design.png)

## DESIGN.md + UX.md

Keep the working surface visible while inspecting a setting. Zoom in or collapse the inspector for more space. 在工作区旁核对设置，可放大画布或收起检查器，保留编辑状态。

[![Cursor · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cursor-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cursor`

`Accept first change` → `1 remaining`

Open **File outline** and press Esc to return. In the UX version, inspect **Module** alongside your work. Try **Focus** to hide the panel.

打开 **File outline**，按 Esc 返回。切到第二版，可在工作区旁核对 **Module**，再点 **Focus** 收起资料区。

## Review · 设计评审

Keep unchanged lines quiet. Let the reviewer accept a hunk in place and inspect the remaining diff.

暖白背景弱化未改行，按差异块采纳或拒绝，避免整文件替换。

**Trade-off · 取舍**　A single full-file replacement hides unrelated edits.

**Check in your project · 项目验收**　Reject one of two hunks and verify that only the accepted lines change.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/cursor.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Bitbucket](https://github.com/Billy775326/frontend-md/wiki/Example-bitbucket) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Expo →](https://github.com/Billy775326/frontend-md/wiki/Example-expo)
