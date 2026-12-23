[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Minimax · 多模态模型选型

**Choose a generation modality**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/minimax/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L101) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L138)

## DESIGN.md

**Visual reference · 视觉参考**　Colored gradient cards differentiate model families. A white comparison matrix can hold exact capability values.

The main task comes first. **Shot brief** follows below. 主任务在上，相关资料在页面下方。

[![Minimax · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/minimax/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L217)

**UX.md**　`Check 12 s shot` → `4 s short`　·　Undo / 返回　`Hide shot check`

Translate the shot duration into remaining capacity for each model. Expose the exact shortfall so a creator can change the model or shorten the take. 把镜头时长换算成可用余量，明确哪一款需要缩短几秒，保留不兼容项供比较。

[![Minimax · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/minimax-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#minimax`

`Require 12 seconds` → `Limit exceeded`

Reset the UX version before trying the second image. **UX.md**　`Check 12 s shot` → `4 s short`　·　Undo / 返回　`Hide shot check`

切换到第二版并重置，再按上面的操作复现右图。打开 **Shot brief**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Start with output type, then align duration, input limits and supported formats for eligible models. Carry the selection into a trial.

渐变卡区分输出类型，进入同类后按时长和格式对齐比较，解释不兼容项。

**Trade-off · 取舍**　A carousel makes people memorize limits across slides.

**Check in your project · 项目验收**　Choose video, then require a duration only one option supports. Explain each exclusion and preserve the chosen output type.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/minimax.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Midjourney](https://github.com/Billy775326/frontend-md/wiki/Example-midjourney) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [Mistral AI →](https://github.com/Billy775326/frontend-md/wiki/Example-mistral-ai)
