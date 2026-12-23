[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Uber · 上车点确认

**Confirm a pickup point**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/uber/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L965) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L211)

## DESIGN.md

**Visual reference · 视觉参考**　A black-and-white structure gives location text high priority beside a map.

The main task comes first. **Location details** follows below. 主任务在上，相关资料在页面下方。

[![Uber · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/uber/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L253)

**UX.md**　`Preview pickup note` → `West · Bus stop`　·　Undo / 返回　`Return to map`

Offer a textual pickup card keyed to the active gate. Recompute the landmark and direction on entrance change before sharing. 按当前入口生成可读上车说明，切换后同步更新方向、站点和地标。

[![Uber · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/uber-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#uber`

`East entrance` → `Gate E`

Reset the UX version before trying the second image. **UX.md**　`Preview pickup note` → `West · Bus stop`　·　Undo / 返回　`Return to map`

切换到第二版并重置，再按上面的操作复现右图。打开 **Location details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the pickup label and address visible while the pin moves. Provide a searchable text alternative to dragging.

黑白地址栏联动地图与入口，文字选择也能更换上车点。

**Trade-off · 取舍**　A pin alone cannot distinguish nearby entrances with the same street address.

**Check in your project · 项目验收**　Select a different entrance by text and verify both marker and summary update before confirmation.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/uber.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Threads](https://github.com/Billy775326/frontend-md/wiki/Example-threads) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Vodafone →](https://github.com/Billy775326/frontend-md/wiki/Example-vodafone)
