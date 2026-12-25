**GitBook · 版本化文档查阅**

**Navigate versioned documentation**　Open the nearest shared parent when a version lacks the topic. Keep the requested path so returning to v2 can recover the example. 旧版缺页时查看最近的共有父级，返回新版仍定位到原章节。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　你维护的旧版缺少当前章节。找到旧版最接近的可用说明，再回新版原主题。

<a name="example-gitbook"></a>

**Same action · 同一步操作**　`Version 1` → `Unavailable in v1`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png" width="49%" align="top" alt="GitBook · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png" width="49%" align="top" alt="GitBook · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png" width="100%" align="top" alt="GitBook · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png" width="100%" align="top" alt="GitBook · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-gitbook)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Developer guide**
>
> Plan a recurring import using the documentation for your version.

**Base example · 基础示例**　`Version 1` → `Unavailable in v1`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Version 2
Version 1
Guide / Imports / Scheduled runs
Unavailable in v1
This topic was added in v2.
Return to v2
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/gitbook/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitbook-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L51)

**Visual reference · 视觉参考**　White paper and a small orange emphasis favor a single reading path.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白色阅读区固定版本，旧版缺少章节时说明并返回最近父级。

**Same action · 同一步操作**　`Version 1` → `Unavailable in v1`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Guide
Imports
Topic missing in v1
Version 2
Version 1
Guide / Imports / Scheduled runs
Unavailable in v1
This topic was added in v2.
Return to v2
Open Imports overview
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gitbook/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitbook-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L61)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A maintainer reading older documentation needs a valid ancestor when the selected topic is missing.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#gitbook`

Reset before each trial. Keep the steps within a trial together. Open **Related guides** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Related guides**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　切到旧版，打开导入概览，回到主题并恢复新版，核对原路径。

`Version 1` → `Open Imports overview` → `Return to topic` → `Return to v2`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L39)

**Separate trial · 重置后另试**

**UX.md**　`Open Imports overview` → `Imports overview · v2`　·　Undo / 返回　`Return to topic`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Version 2
Version 1
Imports overview · v2
Guide / Imports / Scheduled runs
Return to topic
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Ancestry and paths · 层级与路径](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/breadcrumb.md)　Hold the version selector above the white chapter column. Missing chapters return to the closest named parent with a route back to the exact version.

章节缺失回到最近父级，并保留返回原版本的入口。

Keep the documentation version beside the page title. Link to the equivalent section when it exists.

**Trade-off · 取舍**　Sending every version change to the home page loses the reader's task.

**Check in your project · 项目验收**　Select a version missing the current topic. Explain the gap and offer the nearest parent.

**Study prompt · 用户验证**　For regional manuals offer the nearest applicable section. Ask if an unavailable topic was mistaken for a loading failure.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Gamma](https://github.com/Billy775326/frontend-md/wiki/Example-gamma) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-gitbook) · [Intercom →](https://github.com/Billy775326/frontend-md/wiki/Example-intercom)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/gitbook.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L517) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

[↑ Compare · 返回对照图](#user-content-example-gitbook)
