[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# CircleCI · 偶发测试失败分析

**Review flaky test history**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/circleci/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L349) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L17)

## DESIGN.md

**Visual reference · 视觉参考**　Light gray bands and deep navy panels create a natural boundary between summary and diagnostics.

The main task comes first. **Test context** follows below. 主任务在上，相关资料在页面下方。

[![CircleCI · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/circleci/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L17)

**UX.md**　`Pin first log` → `20dc · Attempt 1`　·　Undo / 返回　`Unpin log`

Pin the failed test output to the commit. Keep the timeout available after a passing rerun for comparison. 把首轮失败输出钉在提交号下，重跑成功后仍能核对超时原因。

[![CircleCI · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/circleci-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#circleci`

`Run again` → `Attempt 2 passed`

Reset the UX version before trying the second image. **UX.md**　`Pin first log` → `20dc · Attempt 1`　·　Undo / 返回　`Unpin log`

切换到第二版并重置，再按上面的操作复现右图。打开 **Test context**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Line up attempts by commit and expose the selected failure output below.

浅灰区排列历次结果，深蓝区看日志，重试通过保留失败记录。

**Trade-off · 取舍**　A single green badge for the last retry conceals earlier failures.

**Check in your project · 项目验收**　Rerun once successfully. The failed attempt and its log remain accessible.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/circleci.md) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Algolia](https://github.com/Billy775326/frontend-md/wiki/Example-algolia) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [ClickHouse →](https://github.com/Billy775326/frontend-md/wiki/Example-clickhouse)
