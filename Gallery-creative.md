[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Design & Creative Tools · 设计与创意工具

<a name="examples"></a>

[Airtable](#user-content-example-airtable) · [Clay](#user-content-example-clay) · [Dribbble](#user-content-example-dribbble) · [Figma](#user-content-example-figma) · [Framer](#user-content-example-framer) · [Miro](#user-content-example-miro) · [Sketch](#user-content-example-sketch) · [Webflow](#user-content-example-webflow)

<details>
<summary>All 8 walkthroughs · 按任务打开完整案例（8）</summary>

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

Each pair shows the same action on fictional records. 两版采用同一视觉参考和虚构数据，在同一步截图。

<a name="example-airtable"></a>

## Airtable · 记录视图切换

**Switch record views**　·　`Gallery` → `Gallery view`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png" width="49%" align="top" alt="Airtable · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png" width="49%" align="top" alt="Airtable · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design.png" width="100%" align="top" alt="Airtable · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/airtable-design-ux.png" width="100%" align="top" alt="Airtable · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-airtable)

</details>

Edit the stage on record 31 itself. Both the row and the illustrated card must show that edit, even after switching views. 直接改第 31 条的阶段，表格与画廊共享同一记录，切换后能撤回。

<details>
<summary>Try both pages · 试一试　Gallery</summary>

An editor moves between a grid and gallery while approving a single asset.

色块区分视图，表格和画廊共享记录，切换后保留修改与选中项。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Publication notes**，按 Esc 返回，核对操作结果是否保留。

批准 Orbit，切为画廊，撤回批准，再回表格核对记录编号。

`Approve Orbit` → `Gallery` → `Undo approval` → `Grid`

**UX.md**　`Approve Orbit` → `Approved`　·　Undo / 返回　`Undo approval`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L1)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L1)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-airtable) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/airtable/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-clay"></a>

## Clay · 数据补全预览

**Preview data enrichment**　·　`Keep original city` → `City preserved`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png" width="49%" align="top" alt="Clay · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png" width="49%" align="top" alt="Clay · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design.png" width="100%" align="top" alt="Clay · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/clay-design-ux.png" width="100%" align="top" alt="Clay · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-clay)

</details>

Separate missing values from conflicts before applying supplier data. Focus on the conflicting city without discarding the new headcount. 用冲突筛选只看两个不同的城市，保留原城市后仍可核对补齐的人数。

<details>
<summary>Try both pages · 试一试　Keep original city</summary>

A data steward wants to retain a trusted city while accepting new company information.

彩色卡标记来源，原值与候选并排，只拒绝冲突字段。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Merge policy**，按 Esc 返回，核对操作结果是否保留。

只看冲突，保留原城市，再次审阅，核对团队规模没有被丢弃。

`Conflicts only` → `Keep original city` → `Review again`

**UX.md**　`Conflicts only` → `1 conflict`　·　Undo / 返回　`All fields`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L20)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L12)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-clay) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/clay/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-dribbble"></a>

## Dribbble · 设计作品初选

**Shortlist design work**　·　`Save Orbit` → `2 saved`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png" width="49%" align="top" alt="Dribbble · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png" width="49%" align="top" alt="Dribbble · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design.png" width="100%" align="top" alt="Dribbble · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dribbble-design-ux.png" width="100%" align="top" alt="Dribbble · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-dribbble)

</details>

Let the artist credit open from the work without losing the shortlist. Keep the saved count in view during the detour. 从作品署名进入作者视图，返回时保留搜索和收藏数量。

<details>
<summary>Try both pages · 试一试　Save Orbit</summary>

A curator building a shortlist wants to check the author without losing a second saved design.

白底画廊保留收藏入口，查看作者后回到原作品与选择。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Collection brief**，按 Esc 返回，核对操作结果是否保留。

收藏 Orbit，查看 Arun 的作品集，再返回并取消这次收藏。

`Save Orbit` → `View Arun` → `Back to results` → `Remove Orbit`

**UX.md**　`View Arun` → `Arun · Identity portfolio`　·　Undo / 返回　`Back to results`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L36)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L26)

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-dribbble) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/dribbble/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-figma"></a>

## Figma · 设计稿批注审阅

**Review spatial annotations**　·　`Zoom to pin 3` → `200% · Heading`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png" width="49%" align="top" alt="Figma · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png" width="49%" align="top" alt="Figma · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design.png" width="100%" align="top" alt="Figma · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/figma-design-ux.png" width="100%" align="top" alt="Figma · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-figma)

</details>

Bind resolution to pin 03 on the heading layer. Carry the state into close-up and allow reopening the discussion from the same pin. 把解决状态绑定到标题图层的 03 号批注，缩放后仍可重开该条讨论。

<details>
<summary>Try both pages · 试一试　Zoom to pin 3</summary>

A collaborator needs to resolve one comment on a heading at high zoom and find it again.

黑白框架突出彩色画布，批注绑定元素，缩放后仍能定位。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Layers**，按 Esc 返回，核对操作结果是否保留。

放大到第三条批注，解决后缩回画板，再打开同一条。

`Zoom to pin 3` → `Resolve pin 03` → `Fit artboard` → `Reopen pin 03`

**UX.md**　`Resolve pin 03` → `03 ✓`　·　Undo / 返回　`Reopen pin 03`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L47)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L42)

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-figma) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/figma/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-framer"></a>

## Framer · 页面断点预览

**Preview layout at different widths**　·　`Set 624 px` → `624 px · Custom`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png" width="49%" align="top" alt="Framer · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png" width="49%" align="top" alt="Framer · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png" width="100%" align="top" alt="Framer · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png" width="100%" align="top" alt="Framer · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-framer)

</details>

Measure the actual specimen against its requested width. Keep the ruler outside the artboard so it does not change the measurement. 把标尺放在画板外，对照 800 像素设计宽度，切到非预设值时更新差额。

<details>
<summary>Try both pages · 试一试　Set 624 px</summary>

A designer investigating an intermediate layout needs a reference width and the difference in pixels.

黑色画板外放宽度控制，可直接输入非预设宽度并核对标尺。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Viewport notes**，按 Esc 返回，核对操作结果是否保留。

打开桌面对照，选 624 像素，再恢复 800，核对比例。

`Compare to desktop` → `Set 624 px` → `Use 800 px`

**UX.md**　`Compare to desktop` → `100% of desktop`　·　Undo / 返回　`Hide ruler`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L63)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L56)

[12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-framer) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/framer/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-miro"></a>

## Miro · 白板投票主持

**Facilitate a board vote**　·　`Move idea B` → `now in slot 1`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png" width="49%" align="top" alt="Miro · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png" width="49%" align="top" alt="Miro · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png" width="100%" align="top" alt="Miro · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png" width="100%" align="top" alt="Miro · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-miro)

</details>

Tie each ballot to the idea ID. Moving B changes only its slot, while undoing the vote returns exactly one credit. 投票绑定想法 B，移动位置不丢票，撤票时返还一次额度。

<details>
<summary>Try both pages · 试一试　Move idea B</summary>

A workshop host needs a vote to follow an idea even after cards trade places.

亮黄会话栏显示余票，投票绑定白板对象，移动后票数不变。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Facilitator notes**，按 Esc 返回，核对操作结果是否保留。

投给 B，移到第一格，撤回一票再还原布局，核对票没有留在位置上。

`Vote for B` → `Move idea B` → `Withdraw vote` → `Undo move`

**UX.md**　`Vote for B` → `B · 5 votes`　·　Undo / 返回　`Withdraw vote`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L74)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L72)

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-miro) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/miro/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-sketch"></a>

## Sketch · 组件覆盖值比较

**Compare symbol overrides**　·　`Reset label` → `Label restored`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design.png" width="49%" align="top" alt="Sketch · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design-ux.png" width="49%" align="top" alt="Sketch · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design.png" width="100%" align="top" alt="Sketch · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design-ux.png" width="100%" align="top" alt="Sketch · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-sketch)

</details>

Offer independent resets for text and spacing with a live override count. The instance icon must survive either order of reset. 文字与间距可以分别还原，联动剩余覆盖数，两项都还原后仍保留星形图标。

<details>
<summary>Try both pages · 试一试　Reset label</summary>

A component designer needs to reset copy while preserving an intentional icon override.

灰底等比例并排展示母版与实例，单独重置文案时保留间距与图标。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Override settings**，按 Esc 返回，核对操作结果是否保留。

恢复标签，再单独重置间距，恢复间距后确认图标与标签。

`Reset label` → `Reset padding` → `Restore padding` → `Restore label override`

**UX.md**　`Reset padding` → `2 overrides`　·　Undo / 返回　`Restore padding`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L92)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L86)

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-sketch) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/sketch/UX.md) · [↑ Index · 目录](#user-content-examples)

<a name="example-webflow"></a>

## Webflow · 站点发布检查

**Check a site before publishing**　·　`Fix missing title` → `2 blockers left`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png" width="49%" align="top" alt="Webflow · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png" width="49%" align="top" alt="Webflow · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design.png" width="100%" align="top" alt="Webflow · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/webflow-design-ux.png" width="100%" align="top" alt="Webflow · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-webflow)

</details>

Let the caption blocker open its exact field in context. Retain the caption draft when fixing the independent title issue. 从缺失说明定位到图片文本框，修复页面标题时不丢还未提交的说明。

<details>
<summary>Try both pages · 试一试　Fix missing title</summary>

A publisher needs to fix the title while keeping separate caption and footer problems visible.

深色边栏列出阻塞项，点击定位白色预览中的元素，修复后保留其他问题。

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release checklist**，按 Esc 返回，核对操作结果是否保留。

先定位图注问题，修复标题，确认仍有两个阻塞项，再关掉图注编辑。

`Inspect image 01` → `Fix missing title` → `Close image field`

**UX.md**　`Inspect image 01` → `Caption for image 01`　·　Undo / 返回　`Close image field`

[Data · 示例数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L105)

[UX code · 交互实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L105)

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

</details>

[Walkthrough · 完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-webflow) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/webflow/UX.md) · [↑ Index · 目录](#user-content-examples)

[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions)
