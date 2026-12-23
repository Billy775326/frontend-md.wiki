[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# The Verge · 科技资讯速览

**Scan a technology news feed**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/theverge-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/theverge/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L190)

[![The Verge · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/theverge-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#theverge`

Choose a version and reset before each action. Open **More stories** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **More stories**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Separate the lead story from a compact chronological stream with explicit times and read state.

粗重标题突出头条，时间流紧凑排列，头条更新不打断旧文返回。

**Trade-off · 取舍**　Applying headline scale to every item erases editorial hierarchy.

**Check in your project · 项目验收**　Return from an older item after the lead story changes. Restore the same feed entry.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/theverge.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L949) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

---

[← Suno](https://github.com/Billy775326/frontend-md/wiki/Example-suno) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Threads →](https://github.com/Billy775326/frontend-md/wiki/Example-threads)
