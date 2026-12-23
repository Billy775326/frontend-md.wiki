[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Replicate · 推理结果复现

**Reproduce an inference result**

代码框绑定图片生成时的参数快照，更改种子后仍能复现旧结果。

## 1. Before · 模拟反例

Live edits obscure saved inputs · 当前输入与生成参数混在一起

![Replicate · Live edits obscure saved inputs](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-before.png)

## 2. Layout · 界面设计

Warm paper, monospaced code wells and square example images make parameters and outputs easy to pair.

Bind each preview to a frozen input snapshot. Offer a copyable invocation for that snapshot and mark subsequent edits as pending.

![Replicate · Change seed to 92](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Change seed to 92` → `Unsaved seed 92`

![Replicate · Unsaved seed 92](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A live code block bound only to current controls can misrepresent an earlier result.

**Check in your project · 项目验收**　Change the seed after generation. Copying the previous run still yields its original seed and version.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/replicate.md) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
