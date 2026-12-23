[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# 1win · 实时赛程跟踪

**Follow a live fixture board**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/1win/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L837) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L1)

## DESIGN.md

**Visual reference · 视觉参考**　Dense near-black rails use heavy type with green and blue signals.

The main task comes first. **Matchday** follows below. 主任务在上，相关资料在页面下方。

[![1win · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Matchday nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Matchday。无匹配时可清除条件，恢复原列表。

[![1win · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/1win-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#1win`

`Refresh scores` → `Orchard 2`

Open **Matchday** and press Esc to return. In the UX version, inspect **Competition** alongside your work. Try **Focus** to hide the panel.

打开 **Matchday**，按 Esc 返回。切到第二版，可在工作区旁核对 **Competition**，再点 **Focus** 收起资料区。

## Review · 设计评审

For a read-only score board, anchor the chosen match and pair live indicators with text and update time.

深色密集赛程用文字配状态色，比分刷新后固定当前赛事与焦点。

**Trade-off · 取舍**　Automatic rail rotation moves a match away while someone is reading it.

**Check in your project · 项目验收**　Update three scores while one fixture has focus. Its position and focus stay stable.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/1win.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

---

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Al Jazeera →](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera)
