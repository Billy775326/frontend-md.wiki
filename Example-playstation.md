[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# PlayStation · 游戏版本内容核对

**Check game edition contents**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/playstation/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L917) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L140)

## DESIGN.md

**Visual reference · 视觉参考**　Black, white and saturated blue chapters separate atmosphere from product detail.

The main task comes first. **Edition guide** follows below. 主任务在上，相关资料在页面下方。

[![PlayStation · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/playstation/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L168)

**UX.md**　`Edition differences` → `Expansion only`　·　Undo / 返回　`Full contents`

Let a buyer focus on edition differences. Preserve hardware selection and explain when the extra content cannot run. 比较版本时隐藏相同内容，切换旧主机后不能把不兼容扩展算成增值内容。

[![PlayStation · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#playstation`

`Previous console` → `Expansion unavailable`

Reset the UX version before trying the second image. **UX.md**　`Edition differences` → `Expansion only`　·　Undo / 返回　`Full contents`

切换到第二版并重置，再按上面的操作复现右图。打开 **Edition guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use one comparison chapter for platform, included content and upgrade conditions. Keep the chosen edition beside the next action.

明暗章节间集中对齐平台和版本内容，切换平台解释不可用附加项。

**Trade-off · 取舍**　Separate trailers for each edition cannot expose content differences efficiently.

**Check in your project · 项目验收**　Change platform and confirm unavailable editions and their add-ons are explained.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/playstation.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Pinterest](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [SpaceX →](https://github.com/Billy775326/frontend-md/wiki/Example-spacex)
