**DeepSeek · 首次提问**

**Submit a first question**　Offer a locally saved draft before sending. Keep the cobalt action for submitting and leave the editable question in place during an offline retry. 在输入框里先保存草稿，断网后可继续修改和重试。中文输入法选词时不能误发。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　通勤时网络中断了。把问题换个说法再试一次，说明现在有几份问题、分别在哪里。

<a name="example-deepseek"></a>

**Same action · 同一步操作**　`Send question` → `Offline`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png" width="49%" align="top" alt="DeepSeek · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png" width="49%" align="top" alt="DeepSeek · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png" width="100%" align="top" alt="DeepSeek · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png" width="100%" align="top" alt="DeepSeek · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-deepseek)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/deepseek/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deepseek-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L17)

**Visual reference · 视觉参考**　The translucent composer dominates a pale sky. Thin headings leave cobalt to signal submission.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅蓝背景突出单一输入框，中文选词不触发发送，失败保留问题。

**Same action · 同一步操作**　`Send question` → `Offline`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Question · Why do tides change twice a day?
Offline · The question is still here.
Retry
Composed
Offline
Delivery pending
Save a draft here
Local only · Cleared on reset
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/deepseek/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/deepseek-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L41)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A commuter on intermittent Wi-Fi needs to revise a question after losing the connection without sending it twice.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#deepseek`

Reset before each trial. Keep the steps within a trial together. Open **Research notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Research notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　保存初稿，尝试发送，离线时改写再重试，分清本地排队和已收到回答。

`Save a draft here` → `Send question` → `Retry`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L30)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Give the blue composer one send action. Accept a composition candidate with Enter without submitting. A multiline code prompt should expose an explicit run shortcut.

中文选词留在输入框，多行代码另设明确执行方式。

Expose one editable prompt and a visible Send action. Keep a failed question in place with a retry explanation.

**Trade-off · 取舍**　A launcher full of templates would displace the first input on a phone.

**Check in your project · 项目验收**　With a Chinese input method, confirm a candidate without submitting. Then send once and simulate a failure.

**Study prompt · 用户验证**　In a support form separate the outbox from delivery. Ask how many messages reached the agent and watch for repeat submissions.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Cohere](https://github.com/Billy775326/frontend-md/wiki/Example-cohere) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-deepseek) · [ElevenLabs →](https://github.com/Billy775326/frontend-md/wiki/Example-elevenlabs)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/deepseek.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L45) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

[↑ Compare · 返回对照图](#user-content-example-deepseek)
