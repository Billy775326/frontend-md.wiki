**Jenkins · 构建日志诊断**

**Diagnose a build log**　Bookmark the failed line independently of the latest output. Preserve line numbers when switching between the error and the tail. 把失败行固定为书签，切回实时日志后仍保留原行号和错误上下文。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　构建日志还在增长。找到最初缺少的文件，读完最新输出后再回到那一行。

<a name="example-jenkins"></a>

**Same action · 同一步操作**　`Jump to error` → `Line 082`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png" width="49%" align="top" alt="Jenkins · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png" width="49%" align="top" alt="Jenkins · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png" width="100%" align="top" alt="Jenkins · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png" width="100%" align="top" alt="Jenkins · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-jenkins)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Build 419 / Console**
>
> Locate the first failing line in the latest console output.

**Base example · 基础示例**　`Jump to error` → `Line 082`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Stages
01 · Prepare ✓
Jump to error
03 · Report pending
Line 082 · Unit tests
081 loading fixture
082 missing sample.csv
083 tests stopped
Back to latest
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/jenkins/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jenkins-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L61)

**Visual reference · 视觉参考**　Document-like white pages pair a dark header with a contents list and code listings.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　目录按阶段跳转错误行，日志继续追加时保留原阅读位置。

**Same action · 同一步操作**　`Jump to error` → `Line 082`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Prepare
Unit tests · 082
Report pending
Pin failure
Stages
01 · Prepare ✓
Jump to error
03 · Report pending
Line 082 · Unit tests
081 loading fixture
082 missing sample.csv
083 tests stopped
Back to latest
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/jenkins/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jenkins-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L86)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A build owner wants a stable failure line while a log continues to grow.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#jenkins`

Reset before each trial. Keep the steps within a trial together. Open **Build metadata** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Build metadata**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　定位第 82 行并固定，返回最新日志，再用阶段入口核对文件名。

`Jump to error` → `Pin failure` → `Back to latest` → `Jump to error`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L54)

**Separate trial · 重置后另试**

**UX.md**　`Pin failure` → `082 · missing sample.csv`　·　Undo / 返回　`Remove bookmark`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Remove bookmark
082 · missing sample.csv
Stages
01 · Prepare ✓
Jump to error
03 · Report pending
Latest output
091 collecting logs
092 writing report
093 build failed
93 lines
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Live updates · 实时变化](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/live.md)　Let the stage index jump to an error line without enabling tail mode. After log rotation, identify the original build before offering newer output.

跳错行时暂停跟随，日志轮换后先标明原构建。

Use stage anchors in the contents list. Jump to the first error with neighboring lines and a stable line link.

**Trade-off · 取舍**　A modal per log section makes adjacent context hard to compare.

**Check in your project · 项目验收**　Append output while reading an error. Its line anchor and scroll position stay fixed.

**Study prompt · 用户验证**　Use the same anchor in long import logs with a run ID. Check whether readers return to the first cause or a later symptom.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← GitLab](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-jenkins) · [Lovable →](https://github.com/Billy775326/frontend-md/wiki/Example-lovable)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/jenkins.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L237) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-jenkins)
