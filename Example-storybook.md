**Storybook · 组件状态审阅**

**Inspect component states**　Change the canvas width independently of upload state. Encode both in the share query, including when reproducing the error. 画布宽度独立于上传状态，切换变体后分享链接同时携带状态和宽度。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　把上传失败时的窄屏画面交给同事复现。如何确认切换宽度后链接仍指向失败状态？

<a name="example-storybook"></a>

**Same action · 同一步操作**　`Error variant` → `Retry upload`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png" width="49%" align="top" alt="Storybook · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png" width="49%" align="top" alt="Storybook · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design.png" width="100%" align="top" alt="Storybook · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/storybook-design-ux.png" width="100%" align="top" alt="Storybook · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-storybook)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Button stories**
>
> Inspect an upload control in its resting and error states.

**Base example · 基础示例**　`Error variant` → `Retry upload`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Components / Upload
Default
Error variant
?state=error&w=360
Canvas · 360 px
Retry upload
Upload interrupted. Your file is retained.
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/storybook/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/storybook-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L140)

**Visual reference · 视觉参考**　The dark introduction gives way to a bright catalog with thin separators and documentation navigation.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅色目录与独立画布并排，分享链接保留组件变体和视口。

**Same action · 同一步操作**　`Error variant` → `Retry upload`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Story
Upload
Variant
Error
Canvas
360 px
Use 640 px canvas
Components / Upload
Default
Error variant
?state=error&w=360
Canvas · 360 px
Retry upload
Upload interrupted. Your file is retained.
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/storybook/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/storybook-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L186)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A designer reporting an upload bug must share the failing state at the correct preview width.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#storybook`

Reset before each trial. Keep the steps within a trial together. Open **Component notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Component notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　扩大画布，选错误变体，缩回窄屏，核对链接中仍然是错误状态。

`Use 640 px canvas` → `Error variant` → `Use 360 px canvas`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L118)

**Separate trial · 重置后另试**

**UX.md**　`Use 640 px canvas` → `w=640`　·　Undo / 返回　`Use 360 px canvas`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Use 360 px canvas
Components / Upload
Default
Error variant
?state=idle&w=640
Canvas · 640 px
Choose file
Ready for a PDF.
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Workspace navigation · 工作区导航](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/sidebar.md)　Scope the catalog toggle to the story tree. Hide the tree in isolated canvas mode while keeping the story and viewport in the share link.

开关归属故事树。独立画布收起目录，链接仍保留变体与视口。

Keep the story tree beside an isolated canvas. Encode the selected variant and viewport in its shareable link.

**Trade-off · 取舍**　A gallery of static thumbnails cannot expose focus and error transitions.

**Check in your project · 项目验收**　Open a copied link in a fresh window and verify the same variant, width and interactive state.

**Study prompt · 用户验证**　For an email preview encode client and locale too. Give the link to a second person and compare the reproduced state.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Retool](https://github.com/Billy775326/frontend-md/wiki/Example-retool) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-storybook) · [Superhuman →](https://github.com/Billy775326/frontend-md/wiki/Example-superhuman)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/storybook.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L285) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

[↑ Compare · 返回对照图](#user-content-example-storybook)
