[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Ollama · 本地安装验证

**Verify a local installation**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ollama/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L117) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L166)

## DESIGN.md

**Visual reference · 视觉参考**　A sparse white page centers a black pill and terminal snippet with almost no decoration.

The main task comes first. **Installation notes** follows below. 主任务在上，相关资料在页面下方。

[![Ollama · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/ollama/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L255)

**UX.md**　`Check sample output` → `Version matches`　·　Undo / 返回　`Clear check`

Separate the package action from checking the installed version. Compare the returned string with the expected version before showing a match. 安装与验版本分开，比较示例返回值后才显示匹配，切换系统要重新检查。

[![Ollama · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ollama`

`Linux` → `Linux package`

Reset the UX version before trying the second image. **UX.md**　`Check sample output` → `Version matches`　·　Undo / 返回　`Clear check`

切换到第二版并重置，再按上面的操作复现右图。打开 **Installation notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Place a platform selector above a copyable command and expected output. Keep installation and verification as distinct steps.

极简安装页将平台选择、复制命令和验证输出连在一起，区分已复制与已安装。

**Trade-off · 取舍**　A download-only hero leaves developers guessing whether the runtime works.

**Check in your project · 项目验收**　Change platform after copying. The visible command and clipboard action agree, and verification remains separately labeled.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/ollama.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Mistral AI](https://github.com/Billy775326/frontend-md/wiki/Example-mistral-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [OpenAI →](https://github.com/Billy775326/frontend-md/wiki/Example-openai)
