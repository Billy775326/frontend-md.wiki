[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Character.AI · 角色试聊

**Try a conversation persona**

**给参与者的任务**　想在京都找个歇脚喝茶的地方，又暂时不想注册。问到建议后离开保存流程，还能接着聊吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A curious visitor wants a local tea recommendation before deciding whether the conversation merits an account.

**体验目标**　浅灰底突出试聊内容，保存时再引导登录，关闭后保留所选角色和对话。

Both images show the result of **Keep conversation**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **A walk through Kyoto**
>
> Explore Kyoto with Mika, a local guide who knows the quiet side of the city.

**Base example · 基础示例**　`Keep conversation` → `Sign in to keep this chat`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Kyoto　京都
Mika
Local guide · Kyoto
What should we see before the crowds?
Start at the river. The first bakery opens at six.
Sign in to keep this chat
Your sample is still here.
Keep exploring
Morning walks
Local flavors
Evening routes
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/character-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/character/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/workspace.js#L45)

[![Character.AI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png)

**Visual reference · 视觉参考**　A pale zinc shell recedes behind a white sign-up card and one near-black pill.

## DESIGN.md + UX.md

Let visitors steer a sample conversation before committing. Put the optional follow-up under the reply and keep it attached to its own topic through sign-in. 用话题胶囊切换试聊，把追问留在当前对话。取消保存后，继续刚才的话题。

**Same action · 同一步操作**　`Keep conversation` → `Sign in to keep this chat`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Kyoto　京都
Morning walks
Local flavors
Evening routes
Mika
Local guide · Kyoto
What should we see before the crowds?
Start at the river. The first bakery opens at six.
Ask Mika for a tip
Sign in to keep this chat
Your sample is still here.
Keep exploring
Guest session · Closing this prompt keeps the conversation on this page.
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/character-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/character/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L1)

[![Character.AI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#character`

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
Kyoto　京都
Morning walks
Local flavors
Evening routes
Mika
Local guide · Kyoto
What should we see before the crowds?
Start at the river. The first bakery opens at six.
Hide follow-up
Mika suggests
Follow the river before the shops open.
Keep conversation
Sign in to save · Free to explore
~~~

</details>

## Review · 设计评审

Give a sample exchange the foreground. Offer a clearly labeled sign-in step when a visitor chooses to keep a conversation.

**Trade-off · 取舍**　A registration overlay on entry hides the tone people came to sample.

**Check in your project · 项目验收**　Dismiss sign-in and verify the sample, selected persona and scroll position remain intact.

**Study prompt · 用户验证**　In a guest tour keep saved places separate from trial history. Ask which advice survived and whether an account now exists.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/character.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L21) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Anthropic](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Claude →](https://github.com/Billy775326/frontend-md/wiki/Example-claude)
