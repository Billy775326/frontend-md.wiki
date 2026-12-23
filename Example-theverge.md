[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# The Verge · 科技资讯速览

**Scan a technology news feed**

**给参与者的任务**　收藏上午九点十八分的旧闻。头条更换后，怎样确定收藏没有被新头条替代？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A reader saving a morning story wants to find it after the lead changes.

**体验目标**　粗重标题突出头条，时间流紧凑排列，头条更新不打断旧文返回。

Both images show the result of **Refresh lead**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **The signal**
>
> The latest edition brings together space photography and a return to pocket computing.

**Base example · 基础示例**　`Refresh lead` → `New lead`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
New lead
LATE EDITION
A tiny studio in the clouds
Older lead
Reading · 09:18
A pocket computer returns
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/theverge-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/theverge/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L150)

[![The Verge · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png)

**Visual reference · 视觉参考**　Heavy display lettering and an almost black canvas make headline scale a strong signal.

## DESIGN.md + UX.md

Pin a story by its publication time in the reading list. Keep it reachable even as the large cover headline changes. 把时间流中正在看的文章加入稍后阅读，头条更新时保留原标题与时间。

**Same action · 同一步操作**　`Refresh lead` → `New lead`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Late edition · Only the lead changed. Earlier stories retain their publication times.
New lead
LATE EDITION
A tiny studio in the clouds
Older lead
Reading · 09:18
A pocket computer returns
Save 09:18 story
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/theverge-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/theverge/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L190)

[![The Verge · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#theverge`

Reset before each trial. Keep the steps within a trial together. Open **More stories** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **More stories**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　收藏九点十八分文章，刷新头条，找回收藏并还原旧版头条。

`Save 09:18 story` → `Refresh lead` → `Older lead`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L110)

**Separate trial · 重置后另试**

**UX.md**　`Save 09:18 story` → `Saved · 09:18`　·　Undo / 返回　`Remove saved story`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Orbit
LATE EDITION
A different view from orbit
Refresh lead
Saved · 09:18
A pocket computer returns
Remove saved story
~~~

</details>

## Review · 设计评审

Separate the lead story from a compact chronological stream with explicit times and read state.

**Trade-off · 取舍**　Applying headline scale to every item erases editorial hierarchy.

**Check in your project · 项目验收**　Return from an older item after the lead story changes. Restore the same feed entry.

**Study prompt · 用户验证**　For a daily digest use story IDs independent of rank. Ask whether the saved story became the new headline.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/theverge.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L949) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Suno](https://github.com/Billy775326/frontend-md/wiki/Example-suno) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Threads →](https://github.com/Billy775326/frontend-md/wiki/Example-threads)
