[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# OpenCode AI · 终端命令查阅

**Compare terminal commands**

**给参与者的任务**　同事只需要可粘贴的一行命令。指出哪些文字应保留，以及 JSON 在这里控制什么。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A terminal novice wants to paste an inspection command without its prompt or the sample output.

**体验目标**　等宽手册按参数对齐，展开终端示例后只复制命令，排除提示符和输出。

Both images show the result of **Show command only**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Command reference**
>
> Inspect a project and return a machine-readable file count.

**Base example · 基础示例**　`Show command only` → `Ready to copy`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
inspect
--format · output type
sample inspect --format json
Show transcript
Ready to copy · 1 line
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/opencode.ai-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/opencode.ai/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L160)

[![OpenCode AI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design.png)

**Visual reference · 视觉参考**　Warm paper and monospaced text echo a manual. A dark terminal sample and bracket markers signal a change of context.

## DESIGN.md + UX.md

Separate executable text from the prompt and output. Let a reader inspect the argument in place without changing the command selection. 命令行下就地查看参数用途，切到纯命令时排除提示符和返回结果。

**Same action · 同一步操作**　`Show command only` → `Ready to copy`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
inspect
--format · output type
sample inspect --format json
Executable
sample
Subcommand
inspect
Format
json
Show transcript
Ready to copy · 1 line
Explain --format
Argument reference
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/opencode.ai-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/opencode.ai/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L245)

[![OpenCode AI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/opencode.ai-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#opencode.ai`

Reset before each trial. Keep the steps within a trial together. Open **Options** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Options**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　查看格式参数，只保留命令一行，恢复记录，核对输出没有混入命令。

`Explain --format` → `Show command only` → `Show transcript`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L146)

**Separate trial · 重置后另试**

**UX.md**　`Explain --format` → `Single JSON object`　·　Undo / 返回　`Hide argument help`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
inspect
--format · output type
$ sample inspect --format json
{ "files": 12 }
Show command only
Shell transcript · prompt and output
Hide argument help
--format json → Single JSON object
~~~

</details>

## Review · 设计评审

Align flags with descriptions. Expand examples under each command and copy only executable text.

**Trade-off · 取舍**　Copying the whole transcript would include prompts and prior output.

**Check in your project · 项目验收**　Expand a multiline sample and paste the copied value into plain text. It contains neither shell prompts nor output.

**Study prompt · 用户验证**　With a multiline migration script keep continuations intact. Inspect the pasted text for stray prompts and output lines.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/opencode.ai.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L133) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← OpenAI](https://github.com/Billy775326/frontend-md/wiki/Example-openai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Perplexity →](https://github.com/Billy775326/frontend-md/wiki/Example-perplexity)
