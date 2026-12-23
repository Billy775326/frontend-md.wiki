[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Threads · 社交回复链阅读

**Read a reply chain**

**给参与者的任务**　给 Robin 起草回复，再读上方更早的两条发言。现在回复对象是谁？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A participant replying to Robin wants to read older contributions without retargeting the draft.

**体验目标**　细线分隔回复，保留父帖，展开上方分支不改变当前阅读锚点。

Both images show the result of **Show earlier replies**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Conversation**
>
> Follow the replies to a question about the riverside trail.

**Base example · 基础示例**　`Show earlier replies` → `Nora replied`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Eli · How did the walk go?
Hide earlier replies
Nora replied · Took the east path.Lee replied · Perfect weather.
Selected · Robin replying to Eli
The bridge was finally open.
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/threads-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/threads/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L164)

[![Threads · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png)

**Visual reference · 视觉参考**　System typography and hairline divisions make the post the dominant element.

## DESIGN.md + UX.md

Attach the composer to Robin’s reply. Keep the author and the in-progress text together when older replies expand above it. 把回复框绑定 Robin，展开上方旧回复后保留收件人和草稿。

**Same action · 同一步操作**　`Show earlier replies` → `Nora replied`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Eli
Earlier replies
Robin selected
Eli · How did the walk go?
Hide earlier replies
Nora replied · Took the east path.Lee replied · Perfect weather.
Selected · Robin replying to Eli
The bridge was finally open.
Reply to Robin
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/threads-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/threads/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L201)

[![Threads · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#threads`

Reset before each trial. Keep the steps within a trial together. Open **Conversation details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Conversation details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　起草给 Robin 的回复，展开前文再收起，核对草稿对象。

`Reply to Robin` → `Show earlier replies` → `Hide earlier replies`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L119)

**Separate trial · 重置后另试**

**UX.md**　`Reply to Robin` → `Draft for Robin`　·　Undo / 返回　`Hide reply`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Eli · How did the walk go?
Show earlier replies
2 replies hidden
Selected · Robin replying to Eli
The bridge was finally open.
Hide reply
Draft for Robin ·
~~~

</details>

## Review · 设计评审

Show the parent above a focused reply chain. Expand intervening replies on demand and preserve the reading anchor.

**Trade-off · 取舍**　Flattening all replies obscures who answered whom.

**Check in your project · 项目验收**　Expand a hidden branch above the current reply and verify the same parent and reply remain identifiable.

**Study prompt · 用户验证**　For threaded case notes pin the recipient instead of the row index. Ask who would receive the reply after insertion.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/threads.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L957) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

---

[← The Verge](https://github.com/Billy775326/frontend-md/wiki/Example-theverge) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Uber →](https://github.com/Billy775326/frontend-md/wiki/Example-uber)
