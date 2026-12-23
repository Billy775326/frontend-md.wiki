[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Gemini · 带附件提问

**Compose with attachments**

悬浮输入区就近显示附件进度，单个上传失败时保留其余文件和问题。

## 1. Before · 模拟反例

Files are hidden away from the question · 附件失败原因藏在侧栏

![Gemini · Files are hidden away from the question](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-before.png)

## 2. Layout · 界面设计

A white rail and floating prompt pill sit against a warm ground with a soft blue glow.

Keep file chips and individual upload progress attached to the prompt. Explain which pending file blocks sending.

![Gemini · Remove chart.png](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Remove chart.png` → `Ready to send`

![Gemini · Ready to send](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Hiding uploads in the rail would separate them from the question they qualify.

**Check in your project · 项目验收**　Attach two files, fail one and remove it. The other file and typed question remain ready.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/gemini.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
