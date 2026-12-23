[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Suno · 生成歌曲多版本试听

**Compare generated takes**

深色试听区按提示词归组，切换短版本时校正进度并停止旧音频。

## 1. Before · 模拟反例

Independent players obscure the playhead · 各版本进度相互独立

![Suno · Independent players obscure the playhead](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-before.png)

## 2. Layout · 界面设计

Ivory pills sit on a dark listening surface with expressive cover art.

Group takes by prompt. Synchronize a single playback position across candidates and keep the chosen take labeled.

![Suno · Take B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Take B` → `Clamped to 00:24`

![Suno · Clamped to 00:24](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/suno-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Independent auto-playing cards prevent meaningful listening comparisons.

**Check in your project · 项目验收**　Switch to a shorter take beyond its end. Show the adjusted position and stop the old audio.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/suno.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
