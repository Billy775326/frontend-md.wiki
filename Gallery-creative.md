[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Design & Creative Tools · 设计与创意工具

<a name="examples"></a>

| Example · 示例 | Task · 任务 |
| --- | --- |
| [Airtable](https://github.com/Billy775326/frontend-md/wiki/Example-airtable) | Switch record views · 记录视图切换 |
| [Clay](https://github.com/Billy775326/frontend-md/wiki/Example-clay) | Preview data enrichment · 数据补全预览 |
| [Dribbble](https://github.com/Billy775326/frontend-md/wiki/Example-dribbble) | Shortlist design work · 设计作品初选 |
| [Figma](https://github.com/Billy775326/frontend-md/wiki/Example-figma) | Review spatial annotations · 设计稿批注审阅 |
| [Framer](https://github.com/Billy775326/frontend-md/wiki/Example-framer) | Preview layout at different widths · 页面断点预览 |
| [Miro](https://github.com/Billy775326/frontend-md/wiki/Example-miro) | Facilitate a board vote · 白板投票主持 |
| [Sketch](https://github.com/Billy775326/frontend-md/wiki/Example-sketch) | Compare symbol overrides · 组件覆盖值比较 |
| [Webflow](https://github.com/Billy775326/frontend-md/wiki/Example-webflow) | Check a site before publishing · 站点发布检查 |

The first frame illustrates a fictional problem. Open any image to enlarge it. 首图是模拟反例，点击图片可放大。

## Airtable · 记录视图切换

**Switch record views**

View copies hide record identity · 各视图副本缺少统一记录标识

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Airtable · View copies hide record identity](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-before.png) | ![Airtable · Gallery](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-ui.png) | ![Airtable · Gallery view](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-ux.png) |

**Try · 试一试**　`Gallery` → `Gallery view`

Use colored view selectors above a quiet grid. Keep one selected record when switching to a gallery.

色块区分视图，表格和画廊共享记录，切换后保留修改与选中项。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-airtable) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Clay · 数据补全预览

**Preview data enrichment**

Conflicting data gets overwritten · 冲突字段只能批量覆盖

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Clay · Conflicting data gets overwritten](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-before.png) | ![Clay · Keep original city](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-ui.png) | ![Clay · City preserved](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-ux.png) |

**Try · 试一试**　`Keep original city` → `City preserved`

Give each provider a distinct source card. Show proposed additions beside original values before applying them.

彩色卡标记来源，原值与候选并排，只拒绝冲突字段。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-clay) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Dribbble · 设计作品初选

**Shortlist design work**

Contact actions overwhelm the work · 联系表单挤占作品空间

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Dribbble · Contact actions overwhelm the work](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-before.png) | ![Dribbble · Save Orbit](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-ui.png) | ![Dribbble · 2 saved](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-ux.png) |

**Try · 试一试**　`Save Orbit` → `2 saved`

Put a save toggle beside each work and reveal creator details on inspection. Preserve gallery position.

白底画廊保留收藏入口，查看作者后回到原作品与选择。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-dribbble) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Figma · 设计稿批注审阅

**Review spatial annotations**

Detached comments have no anchor · 评论没有关联画布元素

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Figma · Detached comments have no anchor](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-before.png) | ![Figma · Zoom to pin 3](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-ui.png) | ![Figma · 200% · Heading](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-ux.png) |

**Try · 试一试**　`Zoom to pin 3` → `200% · Heading`

Anchor numbered comments to the selected element. Synchronize a side thread with the canvas marker.

黑白框架突出彩色画布，批注绑定元素，缩放后仍能定位。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-figma) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Framer · 页面断点预览

**Preview layout at different widths**

Only device presets are available · 只能选择预设设备

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Framer · Only device presets are available](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-before.png) | ![Framer · Set 624 px](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-ui.png) | ![Framer · 624 px · Custom](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-ux.png) |

**Try · 试一试**　`Set 624 px` → `624 px · Custom`

Put width handles outside the artboard and pair them with an editable pixel value. Keep the active section centered.

黑色画板外放宽度控制，可直接输入非预设宽度并核对标尺。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-framer) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts) · [↑ Index · 目录](#user-content-examples)

## Miro · 白板投票主持

**Facilitate a board vote**

Voting list loses board positions · 投票列表缺少白板位置

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Miro · Voting list loses board positions](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-before.png) | ![Miro · Move idea B](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-ui.png) | ![Miro · now in slot 1](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-ux.png) |

**Try · 试一试**　`Move idea B` → `now in slot 1`

Pin a session strip with time and remaining votes. Put vote controls on eligible objects with keyboard alternatives.

亮黄会话栏显示余票，投票绑定白板对象，移动后票数不变。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-miro) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Sketch · 组件覆盖值比较

**Compare symbol overrides**

Reset affects all overrides · 重置文案也会清掉其他覆盖值

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Sketch · Reset affects all overrides](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-before.png) | ![Sketch · Reset label](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-ui.png) | ![Sketch · Label restored](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-ux.png) |

**Try · 试一试**　`Reset label` → `Label restored`

Pair the master and instance at equal scale. Reset individual overrides beside their values.

灰底等比例并排展示母版与实例，单独重置文案时保留间距与图标。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-sketch) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Webflow · 站点发布检查

**Check a site before publishing**

No explanation for a blocked action · 发布受阻却没有修正提示

| Before · 模拟反例 | UI · 调整后 | UX · 操作结果 |
| --- | --- | --- |
| ![Webflow · No explanation for a blocked action](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-before.png) | ![Webflow · Fix missing title](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-ui.png) | ![Webflow · 2 blockers left](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-ux.png) |

**Try · 试一试**　`Fix missing title` → `2 blockers left`

Keep the preview white and group outstanding issues in the surrounding frame. Link each issue to its exact element.

深色边栏列出阻塞项，点击定位白色预览中的元素，修复后保留其他问题。

[Full walkthrough · 查看大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-webflow) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
