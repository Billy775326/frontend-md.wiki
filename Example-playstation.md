[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# PlayStation · 游戏版本内容核对

**Check game edition contents**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Choose an edition**
>
> Check which content is available on your console.

**Base example · 基础示例**　`Previous console` → `Expansion unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Current console
Previous console
Content | Core | Deluxe
Base title | Included | Included
Expansion | — | Unsupported
Expansion unavailable · Requires current console
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/playstation-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/playstation/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L140)

[![PlayStation · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png)

**Visual reference · 视觉参考**　Black, white and saturated blue chapters separate atmosphere from product detail.

## DESIGN.md + UX.md

Let a buyer focus on edition differences. Preserve hardware selection and explain when the extra content cannot run. 比较版本时隐藏相同内容，切换旧主机后不能把不兼容扩展算成增值内容。

**UX.md**　`Edition differences` → `Expansion only`　·　Undo / 返回　`Full contents`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Full contents
Expansion only
Current console
Previous console
Content | Core | Deluxe
Expansion | — | Included
Both editions available
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/playstation-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/playstation/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L168)

[![PlayStation · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#playstation`

Choose a version and reset before each action. Open **Edition guide** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Edition guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use one comparison chapter for platform, included content and upgrade conditions. Keep the chosen edition beside the next action.

明暗章节间集中对齐平台和版本内容，切换平台解释不可用附加项。

**Trade-off · 取舍**　Separate trailers for each edition cannot expose content differences efficiently.

**Check in your project · 项目验收**　Change platform and confirm unavailable editions and their add-ons are explained.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/playstation.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L917) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Pinterest](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [SpaceX →](https://github.com/Billy775326/frontend-md/wiki/Example-spacex)
