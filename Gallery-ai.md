[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# AI & LLM Platforms · AI 与大模型平台

<a name="examples"></a>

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

The first frame illustrates a fictional problem. Open any image to enlarge it. 首图是模拟反例，点击图片可放大。

## Anthropic · 研究简报审阅

**Review a research brief**

Evidence detached from the claim · 引用与结论分离

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Anthropic · Evidence detached from the claim](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-before.png) | ![Anthropic · Evidence (3)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-ui.png) | ![Anthropic · Appendix C](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-ux.png) |

**Try · 试一试**　`Evidence [3]` → `Appendix C`

Let reviewers jump from a finding to its evidence in the same reading column. Return to the cited sentence.

象牙色长文靠粗体引句定位结论，引用跳转后回到原句，避免卡片切断论证。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Character.AI · 角色试聊

**Try a conversation persona**

Registration blocks the sample · 注册遮住试聊内容

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Character.AI · Registration blocks the sample](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-before.png) | ![Character.AI · Keep conversation](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-ui.png) | ![Character.AI · Sign in to keep this chat](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-ux.png) |

**Try · 试一试**　`Keep conversation` → `Sign in to keep this chat`

Give a sample exchange the foreground. Offer a clearly labeled sign-in step when a visitor chooses to keep a conversation.

浅灰底突出试聊内容，保存时再引导登录，关闭后保留所选角色和对话。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-character) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Claude · 长文协作修改

**Revise a long draft**

Repeated decisions interrupt reading · 段段都要处理操作

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Claude · Repeated decisions interrupt reading](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-before.png) | ![Claude · Accept revision](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-ui.png) | ![Claude · Revision accepted](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/claude-ux.png) |

**Try · 试一试**　`Accept revision` → `Revision accepted`

Keep prose in a single column and reveal a before-and-after view for a selected passage. Reserve coral for accepting the revision.

暖白正文保留阅读节奏，选中段落再比较修改，珊瑚色只强调采纳。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-claude) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Cohere · 检索实验对比

**Compare retrieval experiments**

The dataset is missing · 分数缺少数据集范围

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Cohere · The dataset is missing](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-before.png) | ![Cohere · Support tickets](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-ui.png) | ![Cohere · Run B unavailable](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-ux.png) |

**Try · 试一试**　`Support tickets` → `Run B unavailable`

Use one band to identify the dataset, then align model scores underneath. Select two runs to inspect mismatched results.

深绿分区标明数据集，表格按同一尺度对齐分数，切换数据集后清除失效对比。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-cohere) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## DeepSeek · 首次提问

**Submit a first question**

Shortcuts push the prompt down · 入口过多挤压提问区

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![DeepSeek · Shortcuts push the prompt down](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-before.png) | ![DeepSeek · Send question](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-ui.png) | ![DeepSeek · Offline](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/deepseek-ux.png) |

**Try · 试一试**　`Send question` → `Offline`

Expose one editable prompt and a visible Send action. Keep a failed question in place with a retry explanation.

浅蓝背景突出单一输入框，中文选词不触发发送，失败保留问题。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-deepseek) · [05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts) · [↑ Index · 目录](#user-content-examples)

## ElevenLabs · 声音试听选型

**Audition a voice sample**

Two players compete · 两路音频同时播放

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![ElevenLabs · Two players compete](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-before.png) | ![ElevenLabs · June](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-ui.png) | ![ElevenLabs · June · 00:08](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/elevenlabs-ux.png) |

**Try · 试一试**　`June` → `June · 00:08`

Keep the same sample sentence and timestamp when switching voices. Put play, pause and duration next to the waveform.

浅色波形卡承载播放和进度，切换音色时沿用同一试读句，避免多段声音重叠。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-elevenlabs) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Index · 目录](#user-content-examples)

## Gemini · 带附件提问

**Compose with attachments**

Files are hidden away from the question · 附件失败原因藏在侧栏

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Gemini · Files are hidden away from the question](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-before.png) | ![Gemini · Remove chart.png](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-ui.png) | ![Gemini · Ready to send](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-ux.png) |

**Try · 试一试**　`Remove chart.png` → `Ready to send`

Keep file chips and individual upload progress attached to the prompt. Explain which pending file blocks sending.

悬浮输入区就近显示附件进度，单个上传失败时保留其余文件和问题。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-gemini) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## Hugging Face · 模型仓库选型

**Select a model repository**

Same short name, no owner · 同名模型未显示归属

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Hugging Face · Same short name, no owner](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-before.png) | ![Hugging Face · field/atlas](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-ui.png) | ![Hugging Face · field/atlas@b22](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/huggingface-ux.png) |

**Try · 试一试**　`field/atlas` → `field/atlas@b22`

Keep namespace, license, task and revision visible together. Pin the revision beside the copy action.

等宽仓库名连同所有者和版本展示，复制时保留完整标识，防止同名误选。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-huggingface) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [↑ Index · 目录](#user-content-examples)

## Jobright · 职位匹配初筛

**Triage job matches**

Scores hide the reason · 只有分数看不出匹配原因

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Jobright · Scores hide the reason](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-before.png) | ![Jobright · Dismiss](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-ui.png) | ![Jobright · 1 job hidden](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jobright-ux.png) |

**Try · 试一试**　`Dismiss` → `1 job hidden`

Group jobs by review state and show a short reason for each match. Place Save alongside the job and offer recovery after dismissal.

薄荷色分组区分待看和已看，职位旁列出匹配依据，撤销忽略后回原位。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-jobright) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## LangChain · 智能体执行追踪

**Trace an agent run**

Identical calls lack trace IDs · 同名调用缺少标识

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![LangChain · Identical calls lack trace IDs](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-before.png) | ![LangChain · Search 02](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-ui.png) | ![LangChain · span_b2](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/langchain-ux.png) |

**Try · 试一试**　`Search 02` → `span_b2`

Link graph nodes to timed steps. Selecting one step should reveal its input, output and parent span without replacing the trace.

深色节点图联动时间线，按调用标识定位重复步骤，保留父级上下文。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-langchain) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Midjourney · 生成图变体评选

**Compare image variations**

The candidate replaces the reference · 切换候选后参考图消失

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Midjourney · The candidate replaces the reference](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-before.png) | ![Midjourney · Candidate B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-ui.png) | ![Midjourney · Seed 78](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/midjourney-ux.png) |

**Try · 试一试**　`Candidate B` → `Seed 78`

Use the quiet workspace for a contact sheet. Pin one reference and synchronize zoom between it and the candidate.

浅色工作区固定参考图并同步缩放，选图时收起高对比品牌装饰。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-midjourney) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Minimax · 多模态模型选型

**Choose a generation modality**

Each slide hides the other limit · 轮播需要记住上一项限制

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Minimax · Each slide hides the other limit](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-before.png) | ![Minimax · Require 12 seconds](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-ui.png) | ![Minimax · Limit exceeded](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-ux.png) |

**Try · 试一试**　`Require 12 seconds` → `Limit exceeded`

Start with output type, then align duration, input limits and supported formats for eligible models. Carry the selection into a trial.

渐变卡区分输出类型，进入同类后按时长和格式对齐比较，解释不兼容项。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-minimax) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Mistral AI · 模型部署路径选择

**Choose a model deployment path**

Requirements appear after selection · 选择前看不到部署条件

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Mistral AI · Requirements appear after selection](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-before.png) | ![Mistral AI · Self-managed](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-ui.png) | ![Mistral AI · Local prerequisites](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mistral.ai-ux.png) |

**Try · 试一试**　`Self-managed` → `Local prerequisites`

Use the warm section for a choice between hosted access and self-managed deployment. Reveal the relevant prerequisites and one next step.

日落色负责引入，浅色区说明托管和自部署前提，切换路径时更新准备清单。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-mistral-ai) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Ollama · 本地安装验证

**Verify a local installation**

Download has no verification step · 下载后没有验证步骤

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Ollama · Download has no verification step](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-before.png) | ![Ollama · Linux](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-ui.png) | ![Ollama · Linux package](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-ux.png) |

**Try · 试一试**　`Linux` → `Linux package`

Place a platform selector above a copyable command and expected output. Keep installation and verification as distinct steps.

极简安装页将平台选择、复制命令和验证输出连在一起，区分已复制与已安装。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-ollama) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## OpenAI · 研究发布归档

**Browse a publication archive**

Images replace dates and types · 大图缺少日期与类型

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![OpenAI · Images replace dates and types](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-before.png) | ![OpenAI · Reports only](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-ui.png) | ![OpenAI · 1 report](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/openai-ux.png) |

**Try · 试一试**　`Reports only` → `1 report`

Feature one release, then offer a dated index filtered by subject and content type. Keep the active year when returning from an article.

大图突出重点发布，其余按日期归档，从文章返回时恢复年份与筛选。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-openai) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## OpenCode AI · 终端命令查阅

**Compare terminal commands**

Copy includes output and prompt · 复制范围包含提示符和输出

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![OpenCode AI · Copy includes output and prompt](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-before.png) | ![OpenCode AI · Show command only](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-ui.png) | ![OpenCode AI · Ready to copy](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-ux.png) |

**Try · 试一试**　`Show command only` → `Ready to copy`

Align flags with descriptions. Expand examples under each command and copy only executable text.

等宽手册按参数对齐，展开终端示例后只复制命令，排除提示符和输出。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-opencode-ai) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Perplexity · 回答引用核验

**Check answer citations**

References lack claim anchors · 文末来源没有主张锚点

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Perplexity · References lack claim anchors](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-before.png) | ![Perplexity · (2) Leaf pigments](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-ui.png) | ![Perplexity · Source 02](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/perplexity-ux.png) |

**Try · 试一试**　`[2] Leaf pigments` → `Source 02`

Tie each claim to a numbered source. Open evidence alongside the passage or in a returnable sheet on phones.

细分隔线让正文优先，逐条主张绑定来源，收起证据后聚焦原引用。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-perplexity) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

## Replicate · 推理结果复现

**Reproduce an inference result**

Live edits obscure saved inputs · 当前输入与生成参数混在一起

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Replicate · Live edits obscure saved inputs](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-before.png) | ![Replicate · Change seed to 92](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-ui.png) | ![Replicate · Unsaved seed 92](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/replicate-ux.png) |

**Try · 试一试**　`Change seed to 92` → `Unsaved seed 92`

Bind each preview to a frozen input snapshot. Offer a copyable invocation for that snapshot and mark subsequent edits as pending.

代码框绑定图片生成时的参数快照，更改种子后仍能复现旧结果。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-replicate) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Runway · 视频片段裁切

**Trim a video shot**

Tools displace the shot · 工具栏占据取景空间

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Runway · Tools displace the shot](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-before.png) | ![Runway · Trim to selection](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-ui.png) | ![Runway · Clip duration · 6 s](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/runwayml-ux.png) |

**Try · 试一试**　`Trim to selection` → `Clip duration · 6 s`

Place in and out handles directly under the preview. Expose timecode fields for precise keyboard edits and a bounded playback loop.

暗色画面下方放入出点与时间码，键盘可精调，回放限定在选段内。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-runwayml) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts) · [↑ Index · 目录](#user-content-examples)

## Together AI · 推理资源估算

**Estimate inference capacity**

Estimate has no workload context · 吞吐量缺少负载假设

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Together AI · Estimate has no workload context](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-before.png) | ![Together AI · Double concurrency](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-ui.png) | ![Together AI · 16 workers](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/together.ai-ux.png) |

**Try · 试一试**　`Double concurrency` → `16 workers`

Move workload assumptions and estimated throughput into the same light panel. Label units and preserve a baseline for comparison.

深色区介绍能力，浅色区并排显示负载假设和估算值，保留基线与单位。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-together-ai) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

## v0 · 生成页面迭代

**Iterate on a generated screen**

Failed generation replaces the preview · 生成失败覆盖旧预览

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![v0 · Failed generation replaces the preview](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-before.png) | ![v0 · Restore v1](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-ui.png) | ![v0 · v1 restored](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/v0-ux.png) |

**Try · 试一试**　`Restore v1` → `v1 restored`

Keep a preview beside the request. Give each generation its own revision and let a user restore one without losing later drafts.

白色分栏并列需求和预览，生成失败保留已完成版本，恢复旧稿无需覆盖新稿。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-v0) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [↑ Index · 目录](#user-content-examples)

## VoltAgent · 智能体事件排查

**Inspect agent events**

Live updates displace the failure · 实时滚动挤走错误行

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![VoltAgent · Live updates displace the failure](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-before.png) | ![VoltAgent · Pause and inspect](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-ui.png) | ![VoltAgent · 3 newer events](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-ux.png) |

**Try · 试一试**　`Pause and inspect` → `3 newer events`

Reserve green for the selected trace cursor. Pair each event with an explicit outcome and pause following the live tail during inspection.

深色日志用亮绿定位当前事件，查看旧失败时暂停跟随并提示新增数量。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-voltagent) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Index · 目录](#user-content-examples)

## xAI · 模型版本变更阅读

**Read model release notes**

Release pages have no comparison path · 版本介绍缺少切换入口

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![xAI · Release pages have no comparison path](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-before.png) | ![xAI · v2.1](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-ui.png) | ![xAI · March 18](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-ux.png) |

**Try · 试一试**　`v2.1` → `March 18`

Use a version selector above a compact change summary. Put compatibility notes beside the affected feature and link to the prior version.

深色页面用描边选项切换版本，兼容性说明紧跟变化项，便于核对迁移影响。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-x-ai) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
