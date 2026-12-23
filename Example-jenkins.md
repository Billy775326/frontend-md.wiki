[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Jenkins · 构建日志诊断

**Diagnose a build log**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/jenkins-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/jenkins/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L86)

[![Jenkins · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/jenkins-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#jenkins`

Choose a version and reset before each action. Open **Build metadata** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Build metadata**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use stage anchors in the contents list. Jump to the first error with neighboring lines and a stable line link.

目录按阶段跳转错误行，日志继续追加时保留原阅读位置。

**Trade-off · 取舍**　A modal per log section makes adjacent context hard to compare.

**Check in your project · 项目验收**　Append output while reading an error. Its line anchor and scroll position stay fixed.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/jenkins.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L237) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← GitLab](https://github.com/Billy775326/frontend-md/wiki/Example-gitlab) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Lovable →](https://github.com/Billy775326/frontend-md/wiki/Example-lovable)
