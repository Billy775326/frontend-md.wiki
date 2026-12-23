[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# xAI · 模型版本变更阅读

**Read model release notes**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/x.ai/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L189) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L278)

## DESIGN.md

**Visual reference · 视觉参考**　Outlined light pills sit on near-black pages with sparse dusk accents and geometric headings.

The main task comes first. **Migration notes** follows below. 主任务在上，相关资料在页面下方。

[![xAI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/x.ai/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L411)

**UX.md**　`Test string client` → `String accepted`　·　Undo / 返回　`Close client check`

Put a parser check directly below the response sample. Re-evaluate the same string client on each release so a breaking shape is easy to spot. 切换版本时拿同一旧客户端检查返回值，指出从字符串变成对象的具体影响。

[![xAI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/x.ai-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#x.ai`

`v2.1` → `March 18`

Reset the UX version before trying the second image. **UX.md**　`Test string client` → `String accepted`　·　Undo / 返回　`Close client check`

切换到第二版并重置，再按上面的操作复现右图。打开 **Migration notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use a version selector above a compact change summary. Put compatibility notes beside the affected feature and link to the prior version.

深色页面用描边选项切换版本，兼容性说明紧跟变化项，便于核对迁移影响。

**Trade-off · 取舍**　A separate promotional page per version obscures migration differences.

**Check in your project · 项目验收**　Switch versions on a narrow screen. The release date, selected version and relevant changes update together.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/x.ai.md) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← VoltAgent](https://github.com/Billy775326/frontend-md/wiki/Example-voltagent) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)
