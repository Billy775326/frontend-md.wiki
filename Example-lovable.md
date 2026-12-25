**Lovable · 需求转原型**

**Turn a brief into a prototype**　Let the author inspect the plan in a quiet reading view before generating. Keep the sample separate from the editable personal brief. 生成前单独检查提纲，示例和自己的方案使用不同清单，关闭后继续编辑原草稿。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　想借一个园艺示例了解生成结果，但最后仍做自己的项目。怎样确认样例没有混进原方案？

<a name="example-lovable"></a>

**Same action · 同一步操作**　`Try a sample` → `Sample outline`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design.png" width="49%" align="top" alt="Lovable · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design-ux.png" width="49%" align="top" alt="Lovable · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design.png" width="100%" align="top" alt="Lovable · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lovable-design-ux.png" width="100%" align="top" alt="Lovable · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-lovable)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **What shall we build?**
>
> Sketch the first version of a shared reading list.

**Base example · 基础示例**　`Try a sample` → `Sample outline`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Your brief · A reading journal for my book club
Sample outline
Garden planner · Beds, planting dates and reminders
Back to my brief
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/lovable/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lovable-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L76)

**Visual reference · 视觉参考**　A warm parchment ground softens the entry into an unfamiliar creation tool.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　暖色画布先收集简短想法，生成前确认提纲，试用样例后可找回自己的输入。

**Same action · 同一步操作**　`Try a sample` → `Sample outline`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Sample project · Your original brief is on hold
Your brief · A reading journal for my book club
Sample outline
Garden planner · Beds, planting dates and reminders
Back to my brief
Review outline
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/lovable/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/lovable-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L96)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A first-time builder needs an example of a good brief without sacrificing a half-written idea.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#lovable`

Reset before each trial. Keep the steps within a trial together. Open **Project notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　试用园艺样例并查看提纲，回到自己的需求，核对提纲随之恢复。

`Try a sample` → `Review outline` → `Return to editing` → `Back to my brief` → `Review outline`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L63)

**Separate trial · 重置后另试**

**UX.md**　`Review outline` → `1 · Reading list`　·　Undo / 返回　`Return to editing`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Return to editing
Your outline
1 · Reading list
2 · Notes
3 · Next meeting
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Treat a sample in the warm prompt area as a reversible preview. Ask before replacing an outline that the author has already edited.

示例可撤回，覆盖手改提纲前先确认。

Start with a short brief and optional examples. Let a person inspect a proposed outline before generating screens.

**Trade-off · 取舍**　A mandatory configuration wizard demands decisions before the idea is clear.

**Check in your project · 项目验收**　Try a sample, return to the original brief and confirm personal edits were preserved.

**Study prompt · 用户验证**　For resume templates separate example content from the candidate’s saved details. Check for leaked sample items in the final outline.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Jenkins](https://github.com/Billy775326/frontend-md/wiki/Example-jenkins) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-lovable) · [Nuxt →](https://github.com/Billy775326/frontend-md/wiki/Example-nuxt)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/lovable.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L245) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

[↑ Compare · 返回对照图](#user-content-example-lovable)
