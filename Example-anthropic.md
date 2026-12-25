**Anthropic · 研究简报审阅**

**Review a research brief**　Anchor the study limits to Finding 03. Keep the passage on screen so readers can judge whether the evidence applies to them. 在引句旁就能核对样本范围，展开附录时仍看得见论点。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　你准备在简报里写“手机读者也能轻松回到原文”。这句话有证据吗？请指出依据，再接着读刚才的段落。

<a name="example-anthropic"></a>

**Same action · 同一步操作**　`Evidence [3]` → `Appendix C`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design.png" width="49%" align="top" alt="Anthropic · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design-ux.png" width="49%" align="top" alt="Anthropic · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design.png" width="100%" align="top" alt="Anthropic · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design-ux.png" width="100%" align="top" alt="Anthropic · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-anthropic)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Can readers trace a claim?**
>
> How the placement of a citation changes the way people read a research brief.

**Base example · 基础示例**　`Evidence [3]` → `Appendix C`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
ANTHROPIC
Research
Study notes
FIELD NOTES　 /　 READING STUDY　 /　 03
Can readers
trace a claim?
How readers move between a research brief and its sources.
Research desk　 ·　 1 min read
01
Reading order
Readers looked for the main finding before checking the method. Evidence [1]
02
Finding the source
A numbered reference gave readers a way to check the passage. Evidence [2]
03
Returning to the text
Eight readers returned to the passage without help. Evidence [3]
A return to the text tells us where a reader went. It cannot tell us whether they understood the claim.
Appendix C　/　Study 03
Eight of twelve readers returned unaided. The study covered short reports on desktop only.
Audience for the brief
Desktop
Phone
“In a short desktop report, 8 of 12 readers returned to the passage without help.”
Add to brief
Return to finding 03
Field notes　 /　 03
Illustrative study
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/anthropic/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/anthropic-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/anthropic.js#L1)

**Visual reference · 视觉参考**　On ivory pages, a bold sans lead flows into serif prose. Small oat tabs keep navigation subordinate to reading.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　让读者分清研究观察与适用范围，查证后接着读。示例中的 12 次桌面阅读均为虚构数据，无法据此推断手机上的表现。

**Same action · 同一步操作**　`Evidence [3]` → `Appendix C`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
ANTHROPIC
Research
Study notes
FIELD NOTES　 /　 READING STUDY　 /　 03
Can readers
trace a claim?
8 of 12 desktop readers returned to the passage unaided. Phones were not studied.
Cite finding 03
Check phone evidence
Research desk · Short reports · 1 min read
01
Reading order
Evidence [1]
Readers looked for the main finding before checking the method.
02
Finding the source
Evidence [2]
A numbered reference gave readers a way to check the passage.
03
Returning to the text
Evidence [3]
Eight readers returned to the passage without help.
Appendix C　/　Study 03
Audience for the brief
Desktop
Phone
8 of 12 returned unaided
Short reports on desktop only
“In a short desktop report, 8 of 12 readers returned to the passage without help.”
Add to brief
Return to finding 03
A return to the text tells us where a reader went. It cannot tell us whether they understood the claim.
Field notes　 /　 03
Illustrative study
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/anthropic/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/anthropic-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/anthropic.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　Read the third finding, check who was studied and return to the same sentence. Open the second citation to try a failed lookup.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#anthropic`

Reset before each trial. Keep the steps within a trial together. Open **Study notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Study notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先问“这项观察适用于手机吗”，再查看第三条引证、回答问题并返回原句。打开第二条引证，重试后核对来源仍是 B。

**Separate trial · 重置后另试**

**UX.md**　`Check phone evidence` → `No phone sessions`　·　Undo / 返回　`Show desktop result`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
ANTHROPIC
Research
Study notes
FIELD NOTES　 /　 READING STUDY　 /　 03
Can readers
trace a claim?
No phone sessions. We can’t tell how often phone readers would find their way back.
Cite limitation
Show desktop result
Research desk · Short reports · 1 min read
01
Reading order
Evidence [1]
Readers looked for the main finding before checking the method.
02
Finding the source
Evidence [2]
A numbered reference gave readers a way to check the passage.
03
Returning to the text
Evidence [3]
Eight readers returned to the passage without help.
A return to the text tells us where a reader went. It cannot tell us whether they understood the claim.
Field notes　 /　 03
Illustrative study
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Reading in context · 连续阅读](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/reading.md)　Open a short source under its numbered sentence in the ivory column. For a methods appendix spanning several pages, offer a separate reading route with a return link to that finding.

短引证随句展开。长附录单独阅读，返回时定位原论点。

Let reviewers jump from a finding to its evidence in the same reading column. Return to the cited sentence.

**Trade-off · 取舍**　A tile per finding would separate qualifications from claims.

**Check in your project · 项目验收**　Follow the third citation and return by keyboard. The third claim remains in view.

**Reference and proposed test · 参考依据与验证提案**　[Claude citations](https://platform.claude.com/docs/en/build-with-claude/citations)　Citations provide source references. The reading position is a local decision. Cite one passage twice, open it from the second sentence and verify the return point after increasing the text size.

同段材料引用两次，从第二处进入，放大文字后仍应回到第二处。

**Study prompt · 用户验证**　Give participants the mobile question without naming the link. Record the answer, whether they identify the desktop restriction, and which sentence receives focus after returning. An incorrect confident generalization is a failure even when navigation succeeds.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-anthropic) · [Character.AI →](https://github.com/Billy775326/frontend-md/wiki/Example-character)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/anthropic.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L13) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-anthropic)
