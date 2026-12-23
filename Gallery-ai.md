[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# AI & LLM Platforms · AI 与大模型平台

<a name="examples"></a>

- **Read and check evidence · 阅读与查证**　[Anthropic](#user-content-example-anthropic) · [OpenAI](#user-content-example-openai) · [Perplexity](#user-content-example-perplexity)
- **Compose and revise · 对话与创作**　[Character.AI](#user-content-example-character) · [Claude](#user-content-example-claude) · [DeepSeek](#user-content-example-deepseek) · [Gemini](#user-content-example-gemini) · [Jobright](#user-content-example-jobright)
- **Compare generated media · 生成与比较**　[ElevenLabs](#user-content-example-elevenlabs) · [Midjourney](#user-content-example-midjourney) · [Minimax](#user-content-example-minimax) · [Runway](#user-content-example-runwayml) · [v0](#user-content-example-v0)
- **Select and reproduce models · 选型与复现**　[Cohere](#user-content-example-cohere) · [Hugging Face](#user-content-example-huggingface) · [Mistral AI](#user-content-example-mistral-ai) · [Ollama](#user-content-example-ollama) · [Replicate](#user-content-example-replicate) · [Together AI](#user-content-example-together-ai) · [xAI](#user-content-example-x-ai)
- **Inspect and debug · 诊断与调试**　[LangChain](#user-content-example-langchain) · [OpenCode AI](#user-content-example-opencode-ai) · [VoltAgent](#user-content-example-voltagent)

<details>
<summary>All 23 walkthroughs · 按任务打开完整案例（23）</summary>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Anthropic](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic) | Review a research brief · 研究简报审阅 |
| [Character.AI](https://github.com/Billy775326/frontend-md/wiki/Example-character) | Try a conversation persona · 角色试聊 |
| [Claude](https://github.com/Billy775326/frontend-md/wiki/Example-claude) | Revise a long draft · 长文协作修改 |
| [Cohere](https://github.com/Billy775326/frontend-md/wiki/Example-cohere) | Compare retrieval experiments · 检索实验对比 |
| [DeepSeek](https://github.com/Billy775326/frontend-md/wiki/Example-deepseek) | Submit a first question · 首次提问 |
| [ElevenLabs](https://github.com/Billy775326/frontend-md/wiki/Example-elevenlabs) | Audition a voice sample · 声音试听选型 |
| [Gemini](https://github.com/Billy775326/frontend-md/wiki/Example-gemini) | Compose with attachments · 带附件提问 |
| [Hugging Face](https://github.com/Billy775326/frontend-md/wiki/Example-huggingface) | Select a model repository · 模型仓库选型 |
| [Jobright](https://github.com/Billy775326/frontend-md/wiki/Example-jobright) | Triage job matches · 职位匹配初筛 |
| [LangChain](https://github.com/Billy775326/frontend-md/wiki/Example-langchain) | Trace an agent run · 智能体执行追踪 |
| [Midjourney](https://github.com/Billy775326/frontend-md/wiki/Example-midjourney) | Compare image variations · 生成图变体评选 |
| [Minimax](https://github.com/Billy775326/frontend-md/wiki/Example-minimax) | Choose a generation modality · 多模态模型选型 |
| [Mistral AI](https://github.com/Billy775326/frontend-md/wiki/Example-mistral-ai) | Choose a model deployment path · 模型部署路径选择 |
| [Ollama](https://github.com/Billy775326/frontend-md/wiki/Example-ollama) | Verify a local installation · 本地安装验证 |
| [OpenAI](https://github.com/Billy775326/frontend-md/wiki/Example-openai) | Browse a publication archive · 研究发布归档 |
| [OpenCode AI](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai) | Compare terminal commands · 终端命令查阅 |
| [Perplexity](https://github.com/Billy775326/frontend-md/wiki/Example-perplexity) | Check answer citations · 回答引用核验 |
| [Replicate](https://github.com/Billy775326/frontend-md/wiki/Example-replicate) | Reproduce an inference result · 推理结果复现 |
| [Runway](https://github.com/Billy775326/frontend-md/wiki/Example-runwayml) | Trim a video shot · 视频片段裁切 |
| [Together AI](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai) | Estimate inference capacity · 推理资源估算 |
| [v0](https://github.com/Billy775326/frontend-md/wiki/Example-v0) | Iterate on a generated screen · 生成页面迭代 |
| [VoltAgent](https://github.com/Billy775326/frontend-md/wiki/Example-voltagent) | Inspect agent events · 智能体事件排查 |
| [xAI](https://github.com/Billy775326/frontend-md/wiki/Example-x-ai) | Read model release notes · 模型版本变更阅读 |

</details>

Follow the user's decision. A conversation needs control over what is kept, a generated artifact needs a reversible comparison, and a research claim needs a traceable source.

先判断用户在试聊、审阅生成结果、核实证据，还是排查模型运行。试聊优先保护输入，生成结果需要比较与撤回，证据与运行记录必须能追溯。

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-anthropic"></a>

## Anthropic · 研究简报审阅

**Review a research brief**　·　`Evidence [3]` → `Appendix C`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design.png" width="49%" align="top" alt="Anthropic · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design-ux.png" width="49%" align="top" alt="Anthropic · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design.png" width="100%" align="top" alt="Anthropic · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design-ux.png" width="100%" align="top" alt="Anthropic · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-anthropic)

</details>

Anchor the study limits to Finding 03. Keep the passage on screen so readers can judge whether the evidence applies to them. 在引句旁就能核对样本范围，展开附录时仍看得见论点。

<details>
<summary>Try both pages · 试一试　Evidence [3]</summary>

Read the third finding, check who was studied and return to the same sentence. Open the second citation to try a failed lookup.

让读者分清研究观察与适用范围，查证后接着读。示例中的 12 次桌面阅读均为虚构数据，无法据此推断手机上的表现。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Study notes**，按 Esc 返回，核对操作结果是否保留。

先问“这项观察适用于手机吗”，再查看第三条引证、回答问题并返回原句。打开第二条引证，重试后核对来源仍是 B。

**UX.md**　`Check study scope` → `12 desktop sessions`　·　Undo / 返回　`Hide scope`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/anthropic.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/anthropic.js#L1)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/anthropic/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-character"></a>

## Character.AI · 角色试聊

**Try a conversation persona**　·　`Keep conversation` → `Sign in to keep this chat`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png" width="49%" align="top" alt="Character.AI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png" width="49%" align="top" alt="Character.AI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png" width="100%" align="top" alt="Character.AI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png" width="100%" align="top" alt="Character.AI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-character)

</details>

Let visitors steer a sample conversation before committing. Put the optional follow-up under the reply and keep it attached to its own topic through sign-in. 用话题胶囊切换试聊，把追问留在当前对话。取消保存后，继续刚才的话题。

<details>
<summary>Try both pages · 试一试　Keep conversation</summary>

A curious visitor wants a local tea recommendation before deciding whether the conversation merits an account.

浅灰底突出试聊内容，保存时再引导登录，关闭后保留所选角色和对话。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **About Mika**，按 Esc 返回，核对操作结果是否保留。

选吃喝话题，追问后尝试保存，取消登录，换到清晨再回来看追问。

`Local flavors` → `Ask Mika for a tip` → `Keep conversation` → `Keep exploring` → `Morning walks` → `Local flavors`

**UX.md**　`Ask Mika for a tip` → `Mika suggests`　·　Undo / 返回　`Hide follow-up`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/workspace.js#L45)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L1)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-character) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/character/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-claude"></a>

## Claude · 长文协作修改

**Revise a long draft**　·　`Accept revision` → `Revision accepted`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png" width="49%" align="top" alt="Claude · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png" width="49%" align="top" alt="Claude · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design.png" width="100%" align="top" alt="Claude · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-design-ux.png" width="100%" align="top" alt="Claude · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-claude)

</details>

Give the editor a clean reading pass between reviewing the diff and accepting it. Protect both surrounding sentences and keep undo within the passage. 在原段落里切换修订标记和连读预览。通读不等于采纳，采纳后仍可撤回。

<details>
<summary>Try both pages · 试一试　Accept revision</summary>

Read the draft, accept the first edit and decline the second. Undo just the second decision, then check the proposed wording in the reading preview.

作者掌握最后决定权。能看懂建议为什么出现、哪些文字已生效、哪些还可以单独撤销。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Editorial brief**，按 Esc 返回，核对操作结果是否保留。

通读预览后返回，确认尚未采纳。接受第一条、保留第二条原文，再撤销第二次决定。整个过程不应改变首尾句。

**UX.md**　`Read revised paragraph` → `Reading preview`　·　Undo / 返回　`Show revision marks`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/claude.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/claude.js#L1)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-claude) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/claude/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-cohere"></a>

## Cohere · 检索实验对比

**Compare retrieval experiments**　·　`Support tickets` → `Run B unavailable`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design.png" width="49%" align="top" alt="Cohere · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design-ux.png" width="49%" align="top" alt="Cohere · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design.png" width="100%" align="top" alt="Cohere · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design-ux.png" width="100%" align="top" alt="Cohere · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-cohere)

</details>

Compute a difference only across matched evaluation sets. On a dataset switch, retire the previous delta as soon as one run is missing. 仅在同一评测集上计算召回率差值。切到工单集时取消差值，缺测不能算零分。

<details>
<summary>Try both pages · 试一试　Support tickets</summary>

A retrieval lead must decide whether a win on manuals warrants switching the support index.

深绿分区标明数据集，表格按同一尺度对齐分数，切换数据集后清除失效对比。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Evaluation setup**，按 Esc 返回，核对操作结果是否保留。

比较手册召回率，切到工单，解释为什么没有赢家，再切回核对分差。

`Compare recall` → `Support tickets` → `Product manuals`

**UX.md**　`Compare recall` → `3 percentage points`　·　Undo / 返回　`Hide difference`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L3)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L20)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-cohere) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/cohere/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-deepseek"></a>

## DeepSeek · 首次提问

**Submit a first question**　·　`Send question` → `Offline`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png" width="49%" align="top" alt="DeepSeek · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png" width="49%" align="top" alt="DeepSeek · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design.png" width="100%" align="top" alt="DeepSeek · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-design-ux.png" width="100%" align="top" alt="DeepSeek · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-deepseek)

</details>

Offer a locally saved draft before sending. Keep the cobalt action for submitting and leave the editable question in place during an offline retry. 在输入框里先保存草稿，断网后可继续修改和重试。中文输入法选词时不能误发。

<details>
<summary>Try both pages · 试一试　Send question</summary>

A commuter on intermittent Wi-Fi needs to revise a question after losing the connection without sending it twice.

浅蓝背景突出单一输入框，中文选词不触发发送，失败保留问题。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Research notes**，按 Esc 返回，核对操作结果是否保留。

保存初稿，尝试发送，离线时改写再重试，分清本地排队和已收到回答。

`Save a draft here` → `Send question` → `Retry`

**UX.md**　`Save a draft here` → `Saved in this preview`　·　Undo / 返回　`Remove saved copy`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L17)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L41)

[05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-deepseek) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/deepseek/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-elevenlabs"></a>

## ElevenLabs · 声音试听选型

**Audition a voice sample**　·　`June` → `June · 00:08`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design.png" width="49%" align="top" alt="ElevenLabs · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design-ux.png" width="49%" align="top" alt="ElevenLabs · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design.png" width="100%" align="top" alt="ElevenLabs · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-design-ux.png" width="100%" align="top" alt="ElevenLabs · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-elevenlabs)

</details>

Use the waveform as the playback ruler. A phrase jump should move one playhead and keep that time across auditions. 波形和时间码共用一个播放位置，切到另一种声音时从同一句开始。

<details>
<summary>Try both pages · 试一试　June</summary>

A producer is casting two narrators against the same final phrase and needs the voices aligned in time.

浅色波形卡承载播放和进度，切换音色时沿用同一试读句，避免多段声音重叠。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Voice direction**，按 Esc 返回，核对操作结果是否保留。

跳到尾句，交替试听 June 与 Rowan，核对切换前后时间，再回到第八秒。

`Jump to final phrase` → `June` → `Rowan` → `Return to 00:08`

**UX.md**　`Jump to final phrase` → `00:16`　·　Undo / 返回　`Return to 00:08`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L30)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L56)

[03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-elevenlabs) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/elevenlabs/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-gemini"></a>

## Gemini · 带附件提问

**Compose with attachments**　·　`Remove chart.png` → `Ready to send`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design.png" width="49%" align="top" alt="Gemini · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design-ux.png" width="49%" align="top" alt="Gemini · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design.png" width="100%" align="top" alt="Gemini · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design-ux.png" width="100%" align="top" alt="Gemini · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-gemini)

</details>

Resolve the failed chip inside the composer. Retry only the chart or remove it while leaving the report and the prompt intact. 在失败的附件上单独重试，也可选择移除。两条路径都保留已上传的报告和问题。

<details>
<summary>Try both pages · 试一试　Remove chart.png</summary>

A researcher can proceed with the report alone but needs to distinguish omitting a chart from fixing its upload.

悬浮输入区就近显示附件进度，单个上传失败时保留其余文件和问题。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Source library**，按 Esc 返回，核对操作结果是否保留。

移除失败图表，检查报告仍在，再恢复附件并只重试图表。

`Remove chart.png` → `Restore failed attachment` → `Retry chart.png`

**UX.md**　`Retry chart.png` → `chart.png · Ready`　·　Undo / 返回　`Undo retry`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L41)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L82)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-gemini) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/gemini/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-huggingface"></a>

## Hugging Face · 模型仓库选型

**Select a model repository**　·　`field/atlas` → `field/atlas@b22`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png" width="49%" align="top" alt="Hugging Face · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png" width="49%" align="top" alt="Hugging Face · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design.png" width="100%" align="top" alt="Hugging Face · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-design-ux.png" width="100%" align="top" alt="Hugging Face · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-huggingface)

</details>

Disambiguate identical model slugs with a revision-pinned import preview. Refresh owner, revision and license as a unit. 导入预览把所有者和版本绑定，切换同名模型时一起更新许可和引用。

<details>
<summary>Try both pages · 试一试　field/atlas</summary>

An ML engineer needs a reproducible import for one of two identically named classification models.

等宽仓库名连同所有者和版本展示，复制时保留完整标识，防止同名误选。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Evaluation brief**，按 Esc 返回，核对操作结果是否保留。

预览导入，切换到 field 所有者，核对修订，再切回原仓库。

`Preview pinned import` → `field/atlas` → `studio/atlas`

**UX.md**　`Preview pinned import` → `revision="a19"`　·　Undo / 返回　`Close import`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L53)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L102)

[01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-huggingface) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/huggingface/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-jobright"></a>

## Jobright · 职位匹配初筛

**Triage job matches**　·　`Dismiss` → `1 job hidden`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design.png" width="49%" align="top" alt="Jobright · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design-ux.png" width="49%" align="top" alt="Jobright · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design.png" width="100%" align="top" alt="Jobright · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-design-ux.png" width="100%" align="top" alt="Jobright · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-jobright)

</details>

Show which portfolio evidence supports each recommendation. Hiding a role must remove its explanation and undo must restore the original rank. 按职位展开匹配证据，忽略后同步移除该条依据，撤销时按原排序恢复。

<details>
<summary>Try both pages · 试一试　Dismiss</summary>

A candidate screening hybrid roles wants to reconsider a dismissal after checking evidence from a portfolio.

薄荷色分组区分待看和已看，职位旁列出匹配依据，撤销忽略后回原位。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Search preferences**，按 Esc 返回，核对操作结果是否保留。

检查无障碍作品匹配项，忽略职位，再撤销并确认匹配依据仍在。

`Check portfolio fit` → `Dismiss` → `Undo dismissal`

**UX.md**　`Check portfolio fit` → `Accessible forms`　·　Undo / 返回　`Hide criteria`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L65)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L117)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-jobright) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/jobright/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-langchain"></a>

## LangChain · 智能体执行追踪

**Trace an agent run**　·　`Search 02` → `span_b2`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png" width="49%" align="top" alt="LangChain · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png" width="49%" align="top" alt="LangChain · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design.png" width="100%" align="top" alt="LangChain · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-design-ux.png" width="100%" align="top" alt="LangChain · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-langchain)

</details>

Bind each trace node to its measured duration. Show the three calls on one scale with the selected span and parent still identifiable. 三次同名搜索用统一时间尺度比较，选中节点后沿父调用查看输入与结果。

<details>
<summary>Try both pages · 试一试　Search 02</summary>

An agent maintainer needs the slow invocation among three searches with the same display name.

深色节点图联动时间线，按调用标识定位重复步骤，保留父级上下文。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Run details**，按 Esc 返回，核对操作结果是否保留。

展开计时，定位第二次搜索，换到第三次再回来，核对调用标识和父级。

`Plot call times` → `Search 02` → `Search 03` → `Search 02`

**UX.md**　`Plot call times` → `415 ms`　·　Undo / 返回　`Collapse timings`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L79)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L137)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-langchain) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/langchain/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-midjourney"></a>

## Midjourney · 生成图变体评选

**Compare image variations**　·　`Candidate B` → `Seed 78`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png" width="49%" align="top" alt="Midjourney · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png" width="49%" align="top" alt="Midjourney · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design.png" width="100%" align="top" alt="Midjourney · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-design-ux.png" width="100%" align="top" alt="Midjourney · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-midjourney)

</details>

Lock both crops to the same magnification so the horizon remains comparable as candidates change. Keep each seed with its image. 同步放大参考图和候选图，再切换候选图，保持取景和倍率一致，种子跟图走。

<details>
<summary>Try both pages · 试一试　Candidate B</summary>

An art director must judge a horizon against the same reference crop while switching between two candidates.

浅色工作区固定参考图并同步缩放，选图时收起高对比品牌装饰。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Art direction**，按 Esc 返回，核对操作结果是否保留。

放大成对画面，换到候选 B，再缩回全图，核对参考图与两侧种子。

`Zoom pair` → `Candidate B` → `Fit pair`

**UX.md**　`Zoom pair` → `Both crops · 170%`　·　Undo / 返回　`Fit pair`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L97)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L160)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-midjourney) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/midjourney/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-minimax"></a>

## Minimax · 多模态模型选型

**Choose a generation modality**　·　`Require 12 seconds` → `Limit exceeded`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design.png" width="49%" align="top" alt="Minimax · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design-ux.png" width="49%" align="top" alt="Minimax · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design.png" width="100%" align="top" alt="Minimax · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design-ux.png" width="100%" align="top" alt="Minimax · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-minimax)

</details>

Translate the shot duration into remaining capacity for each model. Expose the exact shortfall so a creator can change the model or shorten the take. 把镜头时长换算成可用余量，明确哪一款需要缩短几秒，保留不兼容项供比较。

<details>
<summary>Try both pages · 试一试　Require 12 seconds</summary>

A producer needs an uninterrupted twelve-second shot and cannot hide a shortfall with a cut.

渐变卡区分输出类型，进入同类后按时长和格式对齐比较，解释不兼容项。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Shot brief**，按 Esc 返回，核对操作结果是否保留。

设定十二秒连续镜头，核对两种模型的余量，清除限定后说明谁仍然不够。

`Require 12 seconds` → `Check 12 s shot` → `Hide shot check` → `Clear duration`

**UX.md**　`Check 12 s shot` → `4 s short`　·　Undo / 返回　`Hide shot check`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L107)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L178)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-minimax) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/minimax/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-mistral-ai"></a>

## Mistral AI · 模型部署路径选择

**Choose a model deployment path**　·　`Self-managed` → `Local prerequisites`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design.png" width="49%" align="top" alt="Mistral AI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design-ux.png" width="49%" align="top" alt="Mistral AI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design.png" width="100%" align="top" alt="Mistral AI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-design-ux.png" width="100%" align="top" alt="Mistral AI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mistral-ai)

</details>

Keep the choice of hosting upstream of the checklist. Replace region and access checks with hardware checks as soon as the path changes. 日落色条下先选托管方式，再按路径切换清单，避免沿用另一种部署的准备条件。

<details>
<summary>Try both pages · 试一试　Self-managed</summary>

An infrastructure buyer needs to identify who provisions hardware before choosing a hosting path.

日落色负责引入，浅色区说明托管和自部署前提，切换路径时更新准备清单。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project needs**，按 Esc 返回，核对操作结果是否保留。

切换自托管，核对内存和磁盘，再选托管，确认清单改为区域要求。

`Self-managed` → `Review requirements` → `Hosted`

**UX.md**　`Review requirements` → `Select region`　·　Undo / 返回　`Close checklist`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L121)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L198)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-mistral-ai) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/mistral.ai/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-ollama"></a>

## Ollama · 本地安装验证

**Verify a local installation**　·　`Linux` → `Linux package`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png" width="49%" align="top" alt="Ollama · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png" width="49%" align="top" alt="Ollama · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png" width="100%" align="top" alt="Ollama · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png" width="100%" align="top" alt="Ollama · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ollama)

</details>

Separate the package action from checking the installed version. Compare the returned string with the expected version before showing a match. 安装与验版本分开，比较示例返回值后才显示匹配，切换系统要重新检查。

<details>
<summary>Try both pages · 试一试　Linux</summary>

A new Linux user needs to distinguish obtaining a package from verifying the installed version.

极简安装页将平台选择、复制命令和验证输出连在一起，区分已复制与已安装。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Installation notes**，按 Esc 返回，核对操作结果是否保留。

先看示例输出，切换到 Linux，核对软件包和验证命令，再回到 macOS。

`Check sample output` → `Linux` → `Check sample output` → `Clear check` → `macOS`

**UX.md**　`Check sample output` → `Version matches`　·　Undo / 返回　`Clear check`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L135)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L216)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-ollama) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/ollama/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-openai"></a>

## OpenAI · 研究发布归档

**Browse a publication archive**　·　`Reports only` → `1 report`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png" width="49%" align="top" alt="OpenAI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png" width="49%" align="top" alt="OpenAI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design.png" width="100%" align="top" alt="OpenAI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-design-ux.png" width="100%" align="top" alt="OpenAI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-openai)

</details>

Let the feature open in reading order without losing the archive query. Returning from the report should restore year and format. 在归档页打开报告摘要，返回时保留年份和格式筛选。

<details>
<summary>Try both pages · 试一试　Reports only</summary>

A returning policy reader wants to open a water report without losing the year and format they used to find it.

大图突出重点发布，其余按日期归档，从文章返回时恢复年份与筛选。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **In this edition**，按 Esc 返回，核对操作结果是否保留。

只看报告，阅读水资源文章，回到档案核对年份和条数，再取消筛选。

`Reports only` → `Read Water and cities` → `Back to archive` → `All formats`

**UX.md**　`Read Water and cities` → `How small districts share a river`　·　Undo / 返回　`Back to archive`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L146)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L227)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-openai) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/openai/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-opencode-ai"></a>

## OpenCode AI · 终端命令查阅

**Compare terminal commands**　·　`Show command only` → `Ready to copy`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design.png" width="49%" align="top" alt="OpenCode AI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design-ux.png" width="49%" align="top" alt="OpenCode AI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design.png" width="100%" align="top" alt="OpenCode AI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design-ux.png" width="100%" align="top" alt="OpenCode AI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-opencode-ai)

</details>

Separate executable text from the prompt and output. Let a reader inspect the argument in place without changing the command selection. 命令行下就地查看参数用途，切到纯命令时排除提示符和返回结果。

<details>
<summary>Try both pages · 试一试　Show command only</summary>

A terminal novice wants to paste an inspection command without its prompt or the sample output.

等宽手册按参数对齐，展开终端示例后只复制命令，排除提示符和输出。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Options**，按 Esc 返回，核对操作结果是否保留。

查看格式参数，只保留命令一行，恢复记录，核对输出没有混入命令。

`Explain --format` → `Show command only` → `Show transcript`

**UX.md**　`Explain --format` → `Single JSON object`　·　Undo / 返回　`Hide argument help`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L160)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L245)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/opencode.ai/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-perplexity"></a>

## Perplexity · 回答引用核验

**Check answer citations**　·　`[2] Leaf pigments` → `Source 02`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png" width="49%" align="top" alt="Perplexity · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png" width="49%" align="top" alt="Perplexity · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design.png" width="100%" align="top" alt="Perplexity · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-design-ux.png" width="100%" align="top" alt="Perplexity · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-perplexity)

</details>

Attach each source to the exact clause it supports. Highlight that clause when evidence opens, and return focus to the citation when dismissed. 让两条主张各自带出处，展开后标记对应语句，关闭来源时焦点回到原引用。

<details>
<summary>Try both pages · 试一试　[2] Leaf pigments</summary>

A student writing about leaf color needs to distinguish the claim about light from the claim about pigments.

细分隔线让正文优先，逐条主张绑定来源，收起证据后聚焦原引用。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Reading list**，按 Esc 返回，核对操作结果是否保留。

打开第二条证据，再核对第一条，收起后回到色素引用。

`[2] Leaf pigments` → `[1] Daylight` → `Return to daylight` → `Return to citation`

**UX.md**　`[1] Daylight` → `Source 01`　·　Undo / 返回　`Return to daylight`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L171)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L259)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-perplexity) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/perplexity/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-replicate"></a>

## Replicate · 推理结果复现

**Reproduce an inference result**　·　`Change seed to 92` → `Unsaved seed 92`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png" width="49%" align="top" alt="Replicate · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png" width="49%" align="top" alt="Replicate · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design.png" width="100%" align="top" alt="Replicate · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-design-ux.png" width="100%" align="top" alt="Replicate · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-replicate)

</details>

Keep the saved run immutable. Compare pending parameters against the snapshot and flag exactly what a new run would change. 把已生成图片的参数锁定为快照，调整种子后可逐项比较，恢复后差异归零。

<details>
<summary>Try both pages · 试一试　Change seed to 92</summary>

A designer tweaking a seed wants to send a colleague the parameters that produced the saved image.

代码框绑定图片生成时的参数快照，更改种子后仍能复现旧结果。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Run details**，按 Esc 返回，核对操作结果是否保留。

改变种子，对比快照与草稿，再还原并确认没有差异。

`Change seed to 92` → `Diff parameters` → `Revert to 41`

**UX.md**　`Diff parameters` → `No changes`　·　Undo / 返回　`Close diff`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L184)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L285)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-replicate) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/replicate/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-runwayml"></a>

## Runway · 视频片段裁切

**Trim a video shot**　·　`Trim to selection` → `Clip duration · 6 s`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design.png" width="49%" align="top" alt="Runway · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png" width="49%" align="top" alt="Runway · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design.png" width="100%" align="top" alt="Runway · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-design-ux.png" width="100%" align="top" alt="Runway · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-runwayml)

</details>

Use the space below the frame for a proportional trim track. Preview the selected interval before committing and keep the source recoverable. 画面下方用等比例轨道预览入出点，预览不会裁剪原片，应用后可以恢复。

<details>
<summary>Try both pages · 试一试　Trim to selection</summary>

A film editor must check that a six-second loop ends before the next shot.

暗色画面下方放入出点与时间码，键盘可精调，回放限定在选段内。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Edit list**，按 Esc 返回，核对操作结果是否保留。

裁到四至十秒，预览循环，退出后恢复完整片段。

`Trim to selection` → `Preview range` → `Exit range preview` → `Restore full clip`

**UX.md**　`Preview range` → `Loop · 04–10`　·　Undo / 返回　`Exit range preview`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L196)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L300)

[12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-runwayml) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/runwayml/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-together-ai"></a>

## Together AI · 推理资源估算

**Estimate inference capacity**　·　`Double concurrency` → `16 workers`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design.png" width="49%" align="top" alt="Together AI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design-ux.png" width="49%" align="top" alt="Together AI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design.png" width="100%" align="top" alt="Together AI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-design-ux.png" width="100%" align="top" alt="Together AI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-together-ai)

</details>

Show the assumptions behind capacity alongside comparable time units. Recompute both estimates on every concurrency change. 切换分钟与小时口径，基线和方案一起换算。调整并发时只改变方案。

<details>
<summary>Try both pages · 试一试　Double concurrency</summary>

A capacity planner wants to compare two concurrency levels without confusing minute and hour rates.

深色区介绍能力，浅色区并排显示负载假设和估算值，保留基线与单位。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Workload**，按 Esc 返回，核对操作结果是否保留。

加倍并发，切为小时吞吐量，再重置场景并观察基线。

`Double concurrency` → `Use hourly rates` → `Reset scenario`

**UX.md**　`Use hourly rates` → `4,800 requests / h`　·　Undo / 返回　`Use minute rates`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L204)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L316)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/together.ai/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-v0"></a>

## v0 · 生成页面迭代

**Iterate on a generated screen**　·　`Restore v1` → `v1 restored`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png" width="49%" align="top" alt="v0 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png" width="49%" align="top" alt="v0 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design.png" width="100%" align="top" alt="v0 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-design-ux.png" width="100%" align="top" alt="v0 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-v0)

</details>

Preview the restore target beside the working build. A failed build stays in history and previewing v1 never overwrites v2. 恢复前并排看目标版本和当前可用版本。失败构建留在历史里，预览不改工作版本。

<details>
<summary>Try both pages · 试一试　Restore v1</summary>

A product owner needs to recover an earlier working preview without treating a failed build as the current version.

白色分栏并列需求和预览，生成失败保留已完成版本，恢复旧稿无需覆盖新稿。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Revision notes**，按 Esc 返回，核对操作结果是否保留。

比较可用版本，恢复 v1，切回 v2，确认失败的 v3 仍有记录。

`Compare with v1` → `Restore v1` → `Return to v2`

**UX.md**　`Compare with v1` → `Restore target`　·　Undo / 返回　`Close comparison`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L220)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L335)

[09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-v0) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/v0/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-voltagent"></a>

## VoltAgent · 智能体事件排查

**Inspect agent events**　·　`Pause and inspect` → `3 newer events`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design.png" width="49%" align="top" alt="VoltAgent · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design-ux.png" width="49%" align="top" alt="VoltAgent · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design.png" width="100%" align="top" alt="VoltAgent · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design-ux.png" width="100%" align="top" alt="VoltAgent · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-voltagent)

</details>

Isolate the failure line without consuming buffered events. Preserve the pause state and show the newer count while the filter is active. 单独查失败行时保留暂停位置和新事件计数，恢复跟随后仍可切回完整日志。

<details>
<summary>Try both pages · 试一试　Pause and inspect</summary>

An on-call engineer needs to read one timeout while the event stream continues.

深色日志用亮绿定位当前事件，查看旧失败时暂停跟随并提示新增数量。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trace context**，按 Esc 返回，核对操作结果是否保留。

暂停定位超时，只看失败，取消筛选再恢复跟随。

`Pause and inspect` → `Failures only` → `All events` → `3 newer events · Resume`

**UX.md**　`Failures only` → `1 timeout`　·　Undo / 返回　`All events`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L235)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L358)

[10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-voltagent) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/voltagent/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-x-ai"></a>

## xAI · 模型版本变更阅读

**Read model release notes**　·　`v2.1` → `March 18`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design.png" width="49%" align="top" alt="xAI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design-ux.png" width="49%" align="top" alt="xAI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design.png" width="100%" align="top" alt="xAI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design-ux.png" width="100%" align="top" alt="xAI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-x-ai)

</details>

Put a parser check directly below the response sample. Re-evaluate the same string client on each release so a breaking shape is easy to spot. 切换版本时拿同一旧客户端检查返回值，指出从字符串变成对象的具体影响。

<details>
<summary>Try both pages · 试一试　v2.1</summary>

A client maintainer needs to know whether a string parser can survive an API upgrade.

深色页面用描边选项切换版本，兼容性说明紧跟变化项，便于核对迁移影响。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Migration notes**，按 Esc 返回，核对操作结果是否保留。

在旧版试跑字符串客户端，切换新版核对结构化返回，再切回旧版。

`Test string client` → `v2.1` → `v2.0`

**UX.md**　`Test string client` → `String accepted`　·　Undo / 返回　`Close client check`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L247)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L372)

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-x-ai) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/x.ai/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
