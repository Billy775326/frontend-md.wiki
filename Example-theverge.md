**The Verge · 科技资讯速览**

**Scan a technology news feed**　Pin a story by its publication time in the reading list. Keep it reachable even as the large cover headline changes. 把时间流中正在看的文章加入稍后阅读，头条更新时保留原标题与时间。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　收藏上午九点十八分的旧闻。头条更换后，怎样确定收藏没有被新头条替代？

<a name="example-theverge"></a>

**Same action · 同一步操作**　`Refresh lead` → `New lead`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png" width="49%" align="top" alt="The Verge · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png" width="49%" align="top" alt="The Verge · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design.png" width="100%" align="top" alt="The Verge · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png" width="100%" align="top" alt="The Verge · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-theverge)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/theverge/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/theverge-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L150)

**Visual reference · 视觉参考**　Heavy display lettering and an almost black canvas make headline scale a strong signal.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　粗重标题突出头条，时间流紧凑排列，头条更新不打断旧文返回。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/theverge/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/theverge-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L190)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A reader saving a morning story wants to find it after the lead changes.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#theverge`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Return to an item · 原位返回](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/return.md)　Keep the compact feed item as the return anchor when the lead story changes. If it becomes the lead, follow the article ID across both placements.

头条更新后按文章返回，原条目升为头条也能定位。

Separate the lead story from a compact chronological stream with explicit times and read state.

**Trade-off · 取舍**　Applying headline scale to every item erases editorial hierarchy.

**Check in your project · 项目验收**　Return from an older item after the lead story changes. Restore the same feed entry.

**Study prompt · 用户验证**　For a daily digest use story IDs independent of rank. Ask whether the saved story became the new headline.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Suno](https://github.com/Billy775326/frontend-md/wiki/Example-suno) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-theverge) · [Threads →](https://github.com/Billy775326/frontend-md/wiki/Example-threads)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/theverge.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L949) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-theverge)
