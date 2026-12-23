[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Zapier · 自动化步骤验证

**Test an automation step**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/zapier/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L605) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L204)

## DESIGN.md

**Visual reference · 视觉参考**　Warm cream sections and coffee-colored text make a sequence easy to divide into readable steps.

The main task comes first. **Workflow settings** follows below. 主任务在上，相关资料在页面下方。

[![Zapier · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/zapier/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L252)

**UX.md**　`Trace dependencies` → `Email → Map`　·　Undo / 返回　`Hide dependency path`

Follow the source field through the mapping before notifying. Mark stale downstream steps and suspend notification until the new mapping passes. 沿来源字段查看受影响步骤，改字段后旧测试失效，通知等待重测。

[![Zapier · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/zapier-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#zapier`

`Change source field` → `Retest required`

Reset the UX version before trying the second image. **UX.md**　`Trace dependencies` → `Email → Map`　·　Undo / 返回　`Hide dependency path`

切换到第二版并重置，再按上面的操作复现右图。打开 **Workflow settings**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show a sample input, mapping and test result in the selected step. Mark dependent previews stale after upstream edits.

暖色步骤区展示输入、映射与结果，上游修改后标出待重测的下游步骤。

**Trade-off · 取舍**　One run-all action makes side effects difficult to isolate.

**Check in your project · 项目验收**　Change an upstream field and verify affected steps require a fresh test before activation.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/zapier.md) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

---

[← Todoist](https://github.com/Billy775326/frontend-md/wiki/Example-todoist) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)
