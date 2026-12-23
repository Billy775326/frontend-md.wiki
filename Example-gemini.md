[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Gemini · 带附件提问

**Compose with attachments**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/gemini/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L61) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L72)

## DESIGN.md

**Visual reference · 视觉参考**　A white rail and floating prompt pill sit against a warm ground with a soft blue glow.

The main task comes first. **Source library** follows below. 主任务在上，相关资料在页面下方。

[![Gemini · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/gemini/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L121)

**UX.md**　`Retry chart.png` → `chart.png · Ready`　·　Undo / 返回　`Undo retry`

Resolve the failed chip inside the composer. Retry only the chart or remove it while leaving the report and the prompt intact. 在失败的附件上单独重试，也可选择移除。两条路径都保留已上传的报告和问题。

[![Gemini · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#gemini`

`Remove chart.png` → `Ready to send`

Reset the UX version before trying the second image. **UX.md**　`Retry chart.png` → `chart.png · Ready`　·　Undo / 返回　`Undo retry`

切换到第二版并重置，再按上面的操作复现右图。打开 **Source library**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep file chips and individual upload progress attached to the prompt. Explain which pending file blocks sending.

悬浮输入区就近显示附件进度，单个上传失败时保留其余文件和问题。

**Trade-off · 取舍**　Hiding uploads in the rail would separate them from the question they qualify.

**Check in your project · 项目验收**　Attach two files, fail one and remove it. The other file and typed question remain ready.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/gemini.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← ElevenLabs](https://github.com/Billy775326/frontend-md/wiki/Example-elevenlabs) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Hugging Face →](https://github.com/Billy775326/frontend-md/wiki/Example-huggingface)
