[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# DeepSeek · 首次提问

**Submit a first question**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/deepseek/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L45) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L48)

## DESIGN.md

**Visual reference · 视觉参考**　The translucent composer dominates a pale sky. Thin headings leave cobalt to signal submission.

The main task comes first. **Research notes** follows below. 主任务在上，相关资料在页面下方。

[![DeepSeek · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png)

## DESIGN.md + UX.md

Keep context beside the conversation. Return from details without replacing the active draft. 会话旁保留相关资料，查看后回来仍能继续当前对话。

[![DeepSeek · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#deepseek`

`Send question` → `Offline`

Open **Research notes** and press Esc to return. In the UX version, inspect **Observation** alongside your work. Try **Focus** to hide the panel.

打开 **Research notes**，按 Esc 返回。切到第二版，可在工作区旁核对 **Observation**，再点 **Focus** 收起资料区。

## Review · 设计评审

Expose one editable prompt and a visible Send action. Keep a failed question in place with a retry explanation.

浅蓝背景突出单一输入框，中文选词不触发发送，失败保留问题。

**Trade-off · 取舍**　A launcher full of templates would displace the first input on a phone.

**Check in your project · 项目验收**　With a Chinese input method, confirm a candidate without submitting. Then send once and simulate a failure.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/deepseek.md) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

---

[← Cohere](https://github.com/Billy775326/frontend-md/wiki/Example-cohere) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [ElevenLabs →](https://github.com/Billy775326/frontend-md/wiki/Example-elevenlabs)
