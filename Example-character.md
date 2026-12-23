[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Character.AI · 角色试聊

**Try a conversation persona**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/character/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L21) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/workspace.js#L45)

## DESIGN.md

**Visual reference · 视觉参考**　A pale zinc shell recedes behind a white sign-up card and one near-black pill.

The main task comes first. **About Mika** follows below. 主任务在上，相关资料在页面下方。

[![Character.AI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/character/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L17)

**UX.md**　`Ask Mika for a tip` → `Mika suggests`　·　Undo / 返回　`Hide follow-up`

Let visitors steer a sample conversation before committing. Put the optional follow-up under the reply and keep it attached to its own topic through sign-in. 用话题胶囊切换试聊，把追问留在当前对话。取消保存后，继续刚才的话题。

[![Character.AI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/character-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#character`

`Keep conversation` → `Sign in to keep this chat`

Reset the UX version before trying the second image. **UX.md**　`Ask Mika for a tip` → `Mika suggests`　·　Undo / 返回　`Hide follow-up`

切换到第二版并重置，再按上面的操作复现右图。打开 **About Mika**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Give a sample exchange the foreground. Offer a clearly labeled sign-in step when a visitor chooses to keep a conversation.

浅灰底突出试聊内容，保存时再引导登录，关闭后保留所选角色和对话。

**Trade-off · 取舍**　A registration overlay on entry hides the tone people came to sample.

**Check in your project · 项目验收**　Dismiss sign-in and verify the sample, selected persona and scroll position remain intact.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/character.md) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Anthropic](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Claude →](https://github.com/Billy775326/frontend-md/wiki/Example-claude)
