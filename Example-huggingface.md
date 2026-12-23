[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Hugging Face · 模型仓库选型

**Select a model repository**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/huggingface/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L69) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L84)

## DESIGN.md

**Visual reference · 视觉参考**　Monospaced repository names, compact gray hierarchy and strong black controls favor precise scanning.

The main task comes first. **Evaluation brief** follows below. 主任务在上，相关资料在页面下方。

[![Hugging Face · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/huggingface/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L141)

**UX.md**　`Preview pinned import` → `revision="a19"`　·　Undo / 返回　`Close import`

Disambiguate identical model slugs with a revision-pinned import preview. Refresh owner, revision and license as a unit. 导入预览把所有者和版本绑定，切换同名模型时一起更新许可和引用。

[![Hugging Face · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#huggingface`

`field/atlas` → `field/atlas@b22`

Reset the UX version before trying the second image. **UX.md**　`Preview pinned import` → `revision="a19"`　·　Undo / 返回　`Close import`

切换到第二版并重置，再按上面的操作复现右图。打开 **Evaluation brief**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep namespace, license, task and revision visible together. Pin the revision beside the copy action.

等宽仓库名连同所有者和版本展示，复制时保留完整标识，防止同名误选。

**Trade-off · 取舍**　Logo-led cards obscure differences between similarly named forks.

**Check in your project · 项目验收**　Choose two repositories with the same short name and verify the copied reference includes the correct owner and revision.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/huggingface.md) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

---

[← Gemini](https://github.com/Billy775326/frontend-md/wiki/Example-gemini) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Jobright →](https://github.com/Billy775326/frontend-md/wiki/Example-jobright)
