[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Anthropic · 研究简报审阅

**Review a research brief**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Can readers trace a claim?**
>
> How the placement of a citation changes the way people read a research brief.

**Base example · 基础示例**　`Evidence [3]` → `Appendix C`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
FIELD NOTES / READING STUDY / 03
Finding 03. Readers returned to the passage more often when the citation appeared beside the claim.
Appendix C
Eight of twelve readers returned unaided. Small sample, desktop only.
Return to finding 03
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/anthropic-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/anthropic/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L1)

[![Anthropic · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design.png)

**Visual reference · 视觉参考**　On ivory pages, a bold sans lead flows into serif prose. Small oat tabs keep navigation subordinate to reading.

## DESIGN.md + UX.md

Anchor the study limits to Finding 03. Keep the passage on screen so readers can judge whether the evidence applies to them. 在引句旁就能核对样本范围，展开附录时仍看得见论点。

**UX.md**　`Check study scope` → `12 desktop sessions`　·　Undo / 返回　`Hide scope`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Finding 03
Hide scope
12 desktop sessions · Short reports only
Mobile reading was outside the study.
FIELD NOTES / READING STUDY / 03
Finding 03. Readers returned to the passage more often when the citation appeared beside the claim.
Evidence [3]
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/anthropic-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/anthropic/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L1)

[![Anthropic · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/anthropic-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#anthropic`

Choose a version and reset before each action. Open **Study notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Study notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Let reviewers jump from a finding to its evidence in the same reading column. Return to the cited sentence.

象牙色长文靠粗体引句定位结论，引用跳转后回到原句，避免卡片切断论证。

**Trade-off · 取舍**　A tile per finding would separate qualifications from claims.

**Check in your project · 项目验收**　Follow the third citation and return by keyboard. The third claim remains in view.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/anthropic.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L13) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Character.AI →](https://github.com/Billy775326/frontend-md/wiki/Example-character)
