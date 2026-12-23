[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Suno · 生成歌曲多版本试听

**Compare generated takes**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/suno/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L941) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L175)

## DESIGN.md

**Visual reference · 视觉参考**　Ivory pills sit on a dark listening surface with expressive cover art.

The main task comes first. **Recording notes** follows below. 主任务在上，相关资料在页面下方。

[![Suno · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design.png)

## DESIGN.md + UX.md

Keep the working surface visible while inspecting a setting. Zoom in or collapse the inspector for more space. 在工作区旁核对设置，可放大画布或收起检查器，保留编辑状态。

[![Suno · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#suno`

`Take B` → `Clamped to 00:24`

Open **Recording notes** and press Esc to return. In the UX version, inspect **Take A** alongside your work. Try **Focus** to hide the panel.

打开 **Recording notes**，按 Esc 返回。切到第二版，可在工作区旁核对 **Take A**，再点 **Focus** 收起资料区。

## Review · 设计评审

Group takes by prompt. Synchronize a single playback position across candidates and keep the chosen take labeled.

深色试听区按提示词归组，切换短版本时校正进度并停止旧音频。

**Trade-off · 取舍**　Independent auto-playing cards prevent meaningful listening comparisons.

**Check in your project · 项目验收**　Switch to a shorter take beyond its end. Show the adjusted position and stop the old audio.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/suno.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Spotify](https://github.com/Billy775326/frontend-md/wiki/Example-spotify) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [The Verge →](https://github.com/Billy775326/frontend-md/wiki/Example-theverge)
