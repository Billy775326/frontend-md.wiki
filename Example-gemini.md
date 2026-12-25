**Gemini · 带附件提问**

**Compose with attachments**　Resolve the failed chip inside the composer. Retry only the chart or remove it while leaving the report and the prompt intact. 在失败的附件上单独重试，也可选择移除。两条路径都保留已上传的报告和问题。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　先弄清没有图表时能提交哪些材料，再设法把图表也带上。报告和问题还需要重填吗？

<a name="example-gemini"></a>

**Same action · 同一步操作**　`Remove chart.png` → `Ready to send`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design.png" width="49%" align="top" alt="Gemini · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design-ux.png" width="49%" align="top" alt="Gemini · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design.png" width="100%" align="top" alt="Gemini · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gemini-design-ux.png" width="100%" align="top" alt="Gemini · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-gemini)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Ask about your files**
>
> Draft a summary from the files attached to this conversation.

**Base example · 基础示例**　`Remove chart.png` → `Ready to send`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Prompt · Summarize the attached report.
report.pdf · Ready
1 attachment
Ready to send · Report retained
Restore failed attachment
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/gemini/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gemini-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L41)

**Visual reference · 视觉参考**　A white rail and floating prompt pill sit against a warm ground with a soft blue glow.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　悬浮输入区就近显示附件进度，单个上传失败时保留其余文件和问题。

**Same action · 同一步操作**　`Remove chart.png` → `Ready to send`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Prompt · Summarize the attached report.
report.pdf · Ready
1 attachment
Ready to send · Report retained
Restore failed attachment
Included
report.pdf
Omitted
chart.png
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/gemini/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gemini-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L82)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A researcher can proceed with the report alone but needs to distinguish omitting a chart from fixing its upload.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#gemini`

Reset before each trial. Keep the steps within a trial together. Open **Source library** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Source library**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　移除失败图表，检查报告仍在，再恢复附件并只重试图表。

`Remove chart.png` → `Restore failed attachment` → `Retry chart.png`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L48)

**Separate trial · 重置后另试**

**UX.md**　`Retry chart.png` → `chart.png · Ready`　·　Undo / 返回　`Undo retry`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Prompt · Summarize the attached report.
report.pdf · Ready
chart.png · Ready
Undo retry
Remove chart.png
Ready to send · 2 attachments
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Retry boundary · 重试范围](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/retry.md)　Keep retry on the failed attachment chip above the floating composer. If files form a single signed package, validate and retry the package together.

散件逐个重传，签名包按整体校验与重试。

Keep file chips and individual upload progress attached to the prompt. Explain which pending file blocks sending.

**Trade-off · 取舍**　Hiding uploads in the rail would separate them from the question they qualify.

**Check in your project · 项目验收**　Attach two files, fail one and remove it. The other file and typed question remain ready.

**Study prompt · 用户验证**　In a claims portal badge mandatory documents separately. Ask which files will be sent and check that the report was never reselected.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← ElevenLabs](https://github.com/Billy775326/frontend-md/wiki/Example-elevenlabs) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-gemini) · [Hugging Face →](https://github.com/Billy775326/frontend-md/wiki/Example-huggingface)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/gemini.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L61) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-gemini)
