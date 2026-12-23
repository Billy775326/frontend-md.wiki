[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Minimax · 多模态模型选型

**Choose a generation modality**

渐变卡区分输出类型，进入同类后按时长和格式对齐比较，解释不兼容项。

## 1. Before · 模拟反例

Each slide hides the other limit · 轮播需要记住上一项限制

![Minimax · Each slide hides the other limit](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-before.png)

## 2. Layout · 界面设计

Colored gradient cards differentiate model families. A white comparison matrix can hold exact capability values.

Start with output type, then align duration, input limits and supported formats for eligible models. Carry the selection into a trial.

![Minimax · Require 12 seconds](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Require 12 seconds` → `Limit exceeded`

![Minimax · Limit exceeded](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A carousel makes people memorize limits across slides.

**Check in your project · 项目验收**　Choose video, then require a duration only one option supports. Explain each exclusion and preserve the chosen output type.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/minimax.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
