**Character.AI · 角色试聊**

**Try a conversation persona**　Let visitors steer a sample conversation before committing. Put the optional follow-up under the reply and keep it attached to its own topic through sign-in. 用话题胶囊切换试聊，把追问留在当前对话。取消保存后，继续刚才的话题。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　想在京都找个歇脚喝茶的地方，又暂时不想注册。问到建议后离开保存流程，还能接着聊吗？

<a name="example-character"></a>

**Same action · 同一步操作**　`Keep conversation` → `Sign in to keep this chat`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png" width="49%" align="top" alt="Character.AI · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png" width="49%" align="top" alt="Character.AI · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png" width="100%" align="top" alt="Character.AI · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png" width="100%" align="top" alt="Character.AI · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-character)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **A walk through Kyoto**
>
> Explore Kyoto with Mika, a local guide who knows the quiet side of the city.

**Base example · 基础示例**　`Keep conversation` → `Sign in to keep this chat`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
(character.ai)
About Mika
Close preview
Mika
Kyoto guide
A walk through Kyoto
Sign in to keep this chat
Account sync is unavailable in this offline sample. You can keep a text copy on this device.
Download chat
Keep exploring
Guest chat
Kyoto, Japan
Fictional guide · Local replies
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/character/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/character-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/character.js#L75)

**Visual reference · 视觉参考**　A pale zinc shell recedes behind a white sign-up card and one near-black pill.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅灰底突出试聊内容，保存时再引导登录，关闭后保留所选角色和对话。

**Same action · 同一步操作**　`Keep conversation` → `Sign in to keep this chat`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
(character.ai)
About Mika
Close preview
Mika
Kyoto guide
Trip notes
A walk through Kyoto
Sign in to keep this chat
Account sync is unavailable in this offline sample. You can keep a text copy on this device.
Morning walks · 2 messages
Only this topic is included. Your draft stays in the chat.
Meet me at the river just after sunrise. We can watch the boats go by, then follow the smell of fresh bread.
Download chat
Keep exploring
Guest chat · No account needed
Kyoto, Japan
Fictional guide · Local replies
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/character/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/character-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L1)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A curious visitor wants a local tea recommendation before deciding whether the conversation merits an account.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#character`

Reset before each trial. Keep the steps within a trial together. Open **About Mika** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **About Mika**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　选吃喝话题，追问后尝试保存，取消登录，换到清晨再回来看追问。

`Local flavors` → `Ask Mika for a tip` → `Keep conversation` → `Keep exploring` → `Morning walks` → `Local flavors`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L1)

**Separate trial · 重置后另试**

**UX.md**　`Ask Mika for a tip` → `Mika suggests`　·　Undo / 返回　`Hide follow-up`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
(character.ai)
About Mika
Keep conversation
Mika
Kyoto guide
Trip notes
A walk through Kyoto
Morning walks
Local flavors
Evening routes
You
What should we see before the crowds?
Mika
Meet me at the river just after sunrise. We can watch the boats go by, then follow the smell of fresh bread.
Mika suggests
Cross the little bridge first. The path on the far bank catches the morning sun.
Hide follow-up
Is there a quieter path?
Guest chat · No account needed
Kyoto, Japan
Fictional guide · Local replies
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Delay account choice until the visitor tries to keep the sample. A private conversation needs an identity check before its first message.

公开试聊可延后登录。私人对话先确认身份。

Give a sample exchange the foreground. Offer a clearly labeled sign-in step when a visitor chooses to keep a conversation.

**Trade-off · 取舍**　A registration overlay on entry hides the tone people came to sample.

**Check in your project · 项目验收**　Dismiss sign-in and verify the sample, selected persona and scroll position remain intact.

**Study prompt · 用户验证**　In a guest tour keep saved places separate from trial history. Ask which advice survived and whether an account now exists.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Anthropic](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-character) · [Claude →](https://github.com/Billy775326/frontend-md/wiki/Example-claude)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/character.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L21) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-character)
