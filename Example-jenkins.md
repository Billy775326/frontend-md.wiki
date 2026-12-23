[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Jenkins · 构建日志诊断

**Diagnose a build log**

**给参与者的任务**　构建日志还在增长。找到最初缺少的文件，读完最新输出后再回到那一行。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A build owner wants a stable failure line while a log continues to grow.

**体验目标**　目录按阶段跳转错误行，日志继续追加时保留原阅读位置。

Both images show the result of **Jump to error**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jenkins-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/jenkins/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L61)

[![Jenkins · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design.png)

**Visual reference · 视觉参考**　Document-like white pages pair a dark header with a contents list and code listings.

## DESIGN.md + UX.md

Bookmark the failed line independently of the latest output. Preserve line numbers when switching between the error and the tail. 把失败行固定为书签，切回实时日志后仍保留原行号和错误上下文。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jenkins-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/jenkins/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L86)

[![Jenkins · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#jenkins`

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

## Review · 设计评审

Use stage anchors in the contents list. Jump to the first error with neighboring lines and a stable line link.

**Trade-off · 取舍**　A modal per log section makes adjacent context hard to compare.

**Check in your project · 项目验收**　Append output while reading an error. Its line anchor and scroll position stay fixed.

**Study prompt · 用户验证**　Use the same anchor in long import logs with a run ID. Check whether readers return to the first cause or a later symptom.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/jenkins.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L237) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← GitLab](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Lovable →](https://github.com/Billy775326/frontend-md/wiki/Example-lovable)
