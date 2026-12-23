[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Mistral AI · 模型部署路径选择

**Choose a model deployment path**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mistral.ai/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L109) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L152)

## DESIGN.md

**Visual reference · 视觉参考**　Landscape photography and a sunset stripe establish an expressive introduction over warm, light reading surfaces.

The main task comes first. **Project needs** follows below. 主任务在上，相关资料在页面下方。

[![Mistral AI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/mistral.ai/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L237)

**UX.md**　`Review requirements` → `Select region`　·　Undo / 返回　`Close checklist`

Keep the choice of hosting upstream of the checklist. Replace region and access checks with hardware checks as soon as the path changes. 日落色条下先选托管方式，再按路径切换清单，避免沿用另一种部署的准备条件。

[![Mistral AI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mistral.ai`

`Self-managed` → `Local prerequisites`

Reset the UX version before trying the second image. **UX.md**　`Review requirements` → `Select region`　·　Undo / 返回　`Close checklist`

切换到第二版并重置，再按上面的操作复现右图。打开 **Project needs**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use the warm section for a choice between hosted access and self-managed deployment. Reveal the relevant prerequisites and one next step.

日落色负责引入，浅色区说明托管和自部署前提，切换路径时更新准备清单。

**Trade-off · 取舍**　Two equally prominent hero buttons leave operational requirements unexplained.

**Check in your project · 项目验收**　Switch from hosted to self-managed. Hosted credentials disappear and local resource requirements precede setup.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/mistral.ai.md) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Minimax](https://github.com/Billy775326/frontend-md/wiki/Example-minimax) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Ollama →](https://github.com/Billy775326/frontend-md/wiki/Example-ollama)
