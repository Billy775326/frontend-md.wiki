[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Character.AI · 角色试聊

**Try a conversation persona**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/character-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/character/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/workspace.js#L45)

[![Character.AI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png)

**Visual reference · 视觉参考**　A pale zinc shell recedes behind a white sign-up card and one near-black pill.

## DESIGN.md + UX.md

Let visitors steer a sample conversation before committing. Put the optional follow-up under the reply and keep it attached to its own topic through sign-in. 用话题胶囊切换试聊，把追问留在当前对话。取消保存后，继续刚才的话题。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/character-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/character/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L17)

[![Character.AI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#character`

Choose a version and reset before each action. Open **About Mika** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **About Mika**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Give a sample exchange the foreground. Offer a clearly labeled sign-in step when a visitor chooses to keep a conversation.

浅灰底突出试聊内容，保存时再引导登录，关闭后保留所选角色和对话。

**Trade-off · 取舍**　A registration overlay on entry hides the tone people came to sample.

**Check in your project · 项目验收**　Dismiss sign-in and verify the sample, selected persona and scroll position remain intact.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/character.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L21) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Anthropic](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Claude →](https://github.com/Billy775326/frontend-md/wiki/Example-claude)
