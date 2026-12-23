[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# LangChain · 智能体执行追踪

**Trace an agent run**

深色节点图联动时间线，按调用标识定位重复步骤，保留父级上下文。

## 1. Before · 模拟反例

Identical calls lack trace IDs · 同名调用缺少标识

![LangChain · Identical calls lack trace IDs](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-before.png)

## 2. Layout · 界面设计

An ice-blue graph and timeline stand out on near-black surfaces. Mono labels carry technical identities.

Link graph nodes to timed steps. Selecting one step should reveal its input, output and parent span without replacing the trace.

![LangChain · Search 02](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Search 02` → `span_b2`

![LangChain · span_b2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A graph alone makes repeated calls to the same tool difficult to distinguish.

**Check in your project · 项目验收**　Select the second of three calls with identical names. Graph, time and details all identify the same span.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/langchain.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
