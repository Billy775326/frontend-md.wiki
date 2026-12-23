[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# OpenCode AI · 终端命令查阅

**Compare terminal commands**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/opencode.ai/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L133) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L191)

## DESIGN.md

**Visual reference · 视觉参考**　Warm paper and monospaced text echo a manual. A dark terminal sample and bracket markers signal a change of context.

The main task comes first. **Options** follows below. 主任务在上，相关资料在页面下方。

[![OpenCode AI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/opencode.ai/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L284)

**UX.md**　`Explain --format` → `Single JSON object`　·　Undo / 返回　`Hide argument help`

Separate executable text from the prompt and output. Let a reader inspect the argument in place without changing the command selection. 命令行下就地查看参数用途，切到纯命令时排除提示符和返回结果。

[![OpenCode AI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#opencode.ai`

`Show command only` → `Ready to copy`

Reset the UX version before trying the second image. **UX.md**　`Explain --format` → `Single JSON object`　·　Undo / 返回　`Hide argument help`

切换到第二版并重置，再按上面的操作复现右图。打开 **Options**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Align flags with descriptions. Expand examples under each command and copy only executable text.

等宽手册按参数对齐，展开终端示例后只复制命令，排除提示符和输出。

**Trade-off · 取舍**　Copying the whole transcript would include prompts and prior output.

**Check in your project · 项目验收**　Expand a multiline sample and paste the copied value into plain text. It contains neither shell prompts nor output.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/opencode.ai.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← OpenAI](https://github.com/Billy775326/frontend-md/wiki/Example-openai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Perplexity →](https://github.com/Billy775326/frontend-md/wiki/Example-perplexity)
