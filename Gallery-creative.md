[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Design & Creative Tools · 设计与创意工具

<a name="examples"></a>

<details>
<summary>Browse 8 examples · 按任务选择示例（8）</summary>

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

</details>

Keep the artwork in view. Give each edit a clear target, a preview and a way to restore the prior state.

把画布留给作品，明确每次修改对象，让用户能预览和恢复。

Both versions use the same visual reference, fictional records and primary action. Select an image for its full size.

两版使用同一视觉参考和虚构数据。两版都在同一步截图，其他操作见各自的试走路径。点图查看原图。

## Airtable · 记录视图切换

**Switch record views**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/airtable/UX.md)

**User journey · 用户旅程**　An editor moves between a grid and gallery while approving a single asset.

**体验目标**　色块区分视图，表格和画廊共享记录，切换后保留修改与选中项。

Both images show the result of **Gallery**. 两版在同一步截图，其他操作见下方试走路径。

Edit the stage on record 31 itself. Both the row and the illustrated card must show that edit, even after switching views.

**Base example · 基础示例**　`Gallery` → `Gallery view`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airtable-design.png)

**Same action · 同一步操作**　`Gallery` → `Gallery view`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/airtable-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Airtable · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png) | [![Airtable · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Gallery</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Publication notes**，按 Esc 返回，核对操作结果是否保留。

批准 Orbit，切为画廊，撤回批准，再回表格核对记录编号。

`Approve Orbit` → `Gallery` → `Undo approval` → `Grid`

**UX.md**　`Approve Orbit` → `Approved`　·　Undo / 返回　`Undo approval`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L1)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-airtable) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L1) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Clay · 数据补全预览

**Preview data enrichment**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/clay/UX.md)

**User journey · 用户旅程**　A data steward wants to retain a trusted city while accepting new company information.

**体验目标**　彩色卡标记来源，原值与候选并排，只拒绝冲突字段。

Both images show the result of **Keep original city**. 两版在同一步截图，其他操作见下方试走路径。

Separate missing values from conflicts before applying supplier data. Focus on the conflicting city without discarding the new headcount.

**Base example · 基础示例**　`Keep original city` → `City preserved`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clay-design.png)

**Same action · 同一步操作**　`Keep original city` → `City preserved`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/clay-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Clay · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png) | [![Clay · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Keep original city</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Merge policy**，按 Esc 返回，核对操作结果是否保留。

只看冲突，保留原城市，再次审阅，核对团队规模没有被丢弃。

`Conflicts only` → `Keep original city` → `Review again`

**UX.md**　`Conflicts only` → `1 conflict`　·　Undo / 返回　`All fields`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L12)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-clay) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L20) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Dribbble · 设计作品初选

**Shortlist design work**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/dribbble/UX.md)

**User journey · 用户旅程**　A curator building a shortlist wants to check the author without losing a second saved design.

**体验目标**　白底画廊保留收藏入口，查看作者后回到原作品与选择。

Both images show the result of **Save Orbit**. 两版在同一步截图，其他操作见下方试走路径。

Let the artist credit open from the work without losing the shortlist. Keep the saved count in view during the detour.

**Base example · 基础示例**　`Save Orbit` → `2 saved`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dribbble-design.png)

**Same action · 同一步操作**　`Save Orbit` → `2 saved`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dribbble-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Dribbble · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png) | [![Dribbble · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Save Orbit</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Collection brief**，按 Esc 返回，核对操作结果是否保留。

收藏 Orbit，查看 Arun 的作品集，再返回并取消这次收藏。

`Save Orbit` → `View Arun` → `Back to results` → `Remove Orbit`

**UX.md**　`View Arun` → `Arun · Identity portfolio`　·　Undo / 返回　`Back to results`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L26)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-dribbble) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L36) · [15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Index · 目录](#user-content-examples)

## Figma · 设计稿批注审阅

**Review spatial annotations**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/figma/UX.md)

**User journey · 用户旅程**　A collaborator needs to resolve one comment on a heading at high zoom and find it again.

**体验目标**　黑白框架突出彩色画布，批注绑定元素，缩放后仍能定位。

Both images show the result of **Zoom to pin 3**. 两版在同一步截图，其他操作见下方试走路径。

Bind resolution to pin 03 on the heading layer. Carry the state into close-up and allow reopening the discussion from the same pin.

**Base example · 基础示例**　`Zoom to pin 3` → `200% · Heading`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/figma-design.png)

**Same action · 同一步操作**　`Zoom to pin 3` → `200% · Heading`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/figma-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Figma · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png) | [![Figma · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Zoom to pin 3</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Layers**，按 Esc 返回，核对操作结果是否保留。

放大到第三条批注，解决后缩回画板，再打开同一条。

`Zoom to pin 3` → `Resolve pin 03` → `Fit artboard` → `Reopen pin 03`

**UX.md**　`Resolve pin 03` → `03 ✓`　·　Undo / 返回　`Reopen pin 03`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L42)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-figma) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L47) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Index · 目录](#user-content-examples)

## Framer · 页面断点预览

**Preview layout at different widths**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/framer/UX.md)

**User journey · 用户旅程**　A designer investigating an intermediate layout needs a reference width and the difference in pixels.

**体验目标**　黑色画板外放宽度控制，可直接输入非预设宽度并核对标尺。

Both images show the result of **Set 624 px**. 两版在同一步截图，其他操作见下方试走路径。

Measure the actual specimen against its requested width. Keep the ruler outside the artboard so it does not change the measurement.

**Base example · 基础示例**　`Set 624 px` → `624 px · Custom`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/framer-design.png)

**Same action · 同一步操作**　`Set 624 px` → `624 px · Custom`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/framer-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Framer · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png) | [![Framer · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Set 624 px</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Viewport notes**，按 Esc 返回，核对操作结果是否保留。

打开桌面对照，选 624 像素，再恢复 800，核对比例。

`Compare to desktop` → `Set 624 px` → `Use 800 px`

**UX.md**　`Compare to desktop` → `100% of desktop`　·　Undo / 返回　`Hide ruler`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L56)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-framer) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L63) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts) · [↑ Index · 目录](#user-content-examples)

## Miro · 白板投票主持

**Facilitate a board vote**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/miro/UX.md)

**User journey · 用户旅程**　A workshop host needs a vote to follow an idea even after cards trade places.

**体验目标**　亮黄会话栏显示余票，投票绑定白板对象，移动后票数不变。

Both images show the result of **Move idea B**. 两版在同一步截图，其他操作见下方试走路径。

Tie each ballot to the idea ID. Moving B changes only its slot, while undoing the vote returns exactly one credit.

**Base example · 基础示例**　`Move idea B` → `now in slot 1`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/miro-design.png)

**Same action · 同一步操作**　`Move idea B` → `now in slot 1`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/miro-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Miro · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png) | [![Miro · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Move idea B</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Facilitator notes**，按 Esc 返回，核对操作结果是否保留。

投给 B，移到第一格，撤回一票再还原布局，核对票没有留在位置上。

`Vote for B` → `Move idea B` → `Withdraw vote` → `Undo move`

**UX.md**　`Vote for B` → `B · 5 votes`　·　Undo / 返回　`Withdraw vote`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L72)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-miro) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L74) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Index · 目录](#user-content-examples)

## Sketch · 组件覆盖值比较

**Compare symbol overrides**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/sketch/UX.md)

**User journey · 用户旅程**　A component designer needs to reset copy while preserving an intentional icon override.

**体验目标**　灰底等比例并排展示母版与实例，单独重置文案时保留间距与图标。

Both images show the result of **Reset label**. 两版在同一步截图，其他操作见下方试走路径。

Offer independent resets for text and spacing with a live override count. The instance icon must survive either order of reset.

**Base example · 基础示例**　`Reset label` → `Label restored`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sketch-design.png)

**Same action · 同一步操作**　`Reset label` → `Label restored`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sketch-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Sketch · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design.png) | [![Sketch · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Reset label</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Override settings**，按 Esc 返回，核对操作结果是否保留。

恢复标签，再单独重置间距，恢复间距后确认图标与标签。

`Reset label` → `Reset padding` → `Restore padding` → `Restore label override`

**UX.md**　`Reset padding` → `2 overrides`　·　Undo / 返回　`Restore padding`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L86)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-sketch) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L92) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Index · 目录](#user-content-examples)

## Webflow · 站点发布检查

**Check a site before publishing**　·　[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/webflow/UX.md)

**User journey · 用户旅程**　A publisher needs to fix the title while keeping separate caption and footer problems visible.

**体验目标**　深色边栏列出阻塞项，点击定位白色预览中的元素，修复后保留其他问题。

Both images show the result of **Fix missing title**. 两版在同一步截图，其他操作见下方试走路径。

Let the caption blocker open its exact field in context. Retain the caption draft when fixing the independent title issue.

**Base example · 基础示例**　`Fix missing title` → `2 blockers left`　·　[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/webflow-design.png)

**Same action · 同一步操作**　`Fix missing title` → `2 blockers left`　·　[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/webflow-design-ux.png)

| DESIGN.md | DESIGN.md + UX.md |
| --- | --- |
| [![Webflow · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png) | [![Webflow · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png) |

<details>
<summary>Try both pages · 试一试　Fix missing title</summary>

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release checklist**，按 Esc 返回，核对操作结果是否保留。

先定位图注问题，修复标题，确认仍有两个阻塞项，再关掉图注编辑。

`Inspect image 01` → `Fix missing title` → `Close image field`

**UX.md**　`Inspect image 01` → `Caption for image 01`　·　Undo / 返回　`Close image field`

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L105)

</details>

[Walkthrough · 大图与验收](https://github.com/Billy775326/frontend-md/wiki/Example-webflow) · [Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L105) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
