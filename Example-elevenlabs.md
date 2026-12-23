[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# ElevenLabs · 声音试听选型

**Audition a voice sample**

浅色波形卡承载播放和进度，切换音色时沿用同一试读句，避免多段声音重叠。

## 1. Before · 模拟反例

Two players compete · 两路音频同时播放

![ElevenLabs · Two players compete](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-before.png)

## 2. Layout · 界面设计

Soft photographic gradients distinguish voices on an off-white canvas. The waveform card provides a natural playback target.

Keep the same sample sentence and timestamp when switching voices. Put play, pause and duration next to the waveform.

![ElevenLabs · June](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`June` → `June · 00:08`

![ElevenLabs · June · 00:08](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Simultaneous hover playback makes comparison unintelligible and excludes touch.

**Check in your project · 项目验收**　Switch voices midway. Only one sample plays and its place in the sentence is recoverable.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/elevenlabs.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
