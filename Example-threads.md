**Threads · 社交回复链阅读**

**Read a reply chain**　Attach the composer to Robin’s reply. Keep the author and the in-progress text together when older replies expand above it. 把回复框绑定 Robin，展开上方旧回复后保留收件人和草稿。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　给 Robin 起草回复，再读上方更早的两条发言。现在回复对象是谁？

<a name="example-threads"></a>

**Same action · 同一步操作**　`Show earlier replies` → `Nora replied`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png" width="49%" align="top" alt="Threads · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png" width="49%" align="top" alt="Threads · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design.png" width="100%" align="top" alt="Threads · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/threads-design-ux.png" width="100%" align="top" alt="Threads · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-threads)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/threads/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/threads-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L164)

**Visual reference · 视觉参考**　System typography and hairline divisions make the post the dominant element.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　细线分隔回复，保留父帖，展开上方分支不改变当前阅读锚点。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/threads/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/threads-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L201)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A participant replying to Robin wants to read older contributions without retargeting the draft.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#threads`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Return to an item · 原位返回](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/return.md)　Preserve the parent marker and visible reply when expanding earlier branches. A link to an unrelated conversation needs its own reading position.

展开上方分支不挤走当前回复，跨讨论独立记忆位置。

Show the parent above a focused reply chain. Expand intervening replies on demand and preserve the reading anchor.

**Trade-off · 取舍**　Flattening all replies obscures who answered whom.

**Check in your project · 项目验收**　Expand a hidden branch above the current reply and verify the same parent and reply remain identifiable.

**Study prompt · 用户验证**　For threaded case notes pin the recipient instead of the row index. Ask who would receive the reply after insertion.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← The Verge](https://github.com/Billy775326/frontend-md/wiki/Example-theverge) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-threads) · [Uber →](https://github.com/Billy775326/frontend-md/wiki/Example-uber)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/threads.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L957) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

[↑ Compare · 返回对照图](#user-content-example-threads)
