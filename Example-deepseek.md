[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# DeepSeek · 首次提问

**Submit a first question**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **What would you like to explore?**
>
> Investigate the ocean with a short question and keep a copy of the reply.

**Base example · 基础示例**　`Send question` → `Offline`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Question · Why do tides change twice a day?
Offline · The question is still here.
Retry
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deepseek-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/deepseek/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L17)

[![DeepSeek · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png)

**Visual reference · 视觉参考**　The translucent composer dominates a pale sky. Thin headings leave cobalt to signal submission.

## DESIGN.md + UX.md

Offer a locally saved draft before sending. Keep the cobalt action for submitting and leave the editable question in place during an offline retry. 在输入框里先保存草稿，断网后可继续修改和重试。中文输入法选词时不能误发。

**UX.md**　`Save a draft here` → `Saved in this preview`　·　Undo / 返回　`Remove saved copy`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Question · Why do tides change twice a day?
Send question
Remove saved copy
Saved in this preview
Why do tides change twice a day?
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deepseek-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/deepseek/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L41)

[![DeepSeek · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#deepseek`

Choose a version and reset before each action. Open **Research notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Research notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Expose one editable prompt and a visible Send action. Keep a failed question in place with a retry explanation.

浅蓝背景突出单一输入框，中文选词不触发发送，失败保留问题。

**Trade-off · 取舍**　A launcher full of templates would displace the first input on a phone.

**Check in your project · 项目验收**　With a Chinese input method, confirm a candidate without submitting. Then send once and simulate a failure.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/deepseek.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L45) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

---

[← Cohere](https://github.com/Billy775326/frontend-md/wiki/Example-cohere) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [ElevenLabs →](https://github.com/Billy775326/frontend-md/wiki/Example-elevenlabs)
