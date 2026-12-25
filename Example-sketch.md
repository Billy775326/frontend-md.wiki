**Sketch · 组件覆盖值比较**

**Compare symbol overrides**　Offer independent resets for text and spacing with a live override count. The instance icon must survive either order of reset. 文字与间距可以分别还原，联动剩余覆盖数，两项都还原后仍保留星形图标。

[Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　让标签跟随母版，但保留自己的图标。改动间距后，哪些覆盖项仍然有效？

<a name="example-sketch"></a>

**Same action · 同一步操作**　`Reset label` → `Label restored`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design.png" width="49%" align="top" alt="Sketch · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design-ux.png" width="49%" align="top" alt="Sketch · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design.png" width="100%" align="top" alt="Sketch · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/sketch-design-ux.png" width="100%" align="top" alt="Sketch · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-sketch)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Symbol overrides**
>
> Compare one button instance with its shared symbol.

**Base example · 基础示例**　`Reset label` → `Label restored`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Master
→ Continue
Padding · 12
Instance
★ Continue
Padding · 18
Restore label override
Label restored · Icon and padding kept
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/sketch/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sketch-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L92)

**Visual reference · 视觉参考**　Soft gray fields frame type samples, with black pill actions separated from serif headings.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　灰底等比例并排展示母版与实例，单独重置文案时保留间距与图标。

**Same action · 同一步操作**　`Reset label` → `Label restored`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Master
→ Continue
Padding · 12
Instance
★ Continue
Padding · 18
Restore label override
Label restored · Icon and padding kept
Reset padding
Label
Master
Icon
Local
Padding
Local
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/sketch/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/sketch-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L86)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A component designer needs to reset copy while preserving an intentional icon override.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#sketch`

Reset before each trial. Keep the steps within a trial together. Open **Override settings** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Override settings**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　恢复标签，再单独重置间距，恢复间距后确认图标与标签。

`Reset label` → `Reset padding` → `Restore padding` → `Restore label override`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L73)

**Separate trial · 重置后另试**

**UX.md**　`Reset padding` → `2 overrides`　·　Undo / 返回　`Restore padding`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Master
→ Continue
Padding · 12
Instance
★ Save draft
Padding · 12
Reset label
2 overrides
Restore padding
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Selection and detail · 选中与详情](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/inspector.md)　Offer reset at the changed text property alongside the master. Reserve a whole-instance reset for an explicit review of all overrides.

只在被改文案旁重置，整实例重置先列出覆盖项。

Pair the master and instance at equal scale. Reset individual overrides beside their values.

**Trade-off · 取舍**　A global reset risks replacing intentional customization.

**Check in your project · 项目验收**　Reset only the label and verify custom spacing and icon remain.

**Study prompt · 用户验证**　For inherited email styles reset one property at a time. Ask which instance overrides are still active.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Miro](https://github.com/Billy775326/frontend-md/wiki/Example-miro) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#user-content-example-sketch) · [Webflow →](https://github.com/Billy775326/frontend-md/wiki/Example-webflow)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/sketch.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L661) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-sketch)
