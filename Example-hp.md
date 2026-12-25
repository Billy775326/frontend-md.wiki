**HP · 设备支持查询**

**Find support for a device**　Tie the package check to model and OS together. Update the package identifier when the model changes so old downloads cannot carry over. 型号与系统共同决定驱动包，换机后复核包名，防止沿用旧下载。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　同一系列的两台电脑需要不同驱动。为十四代机器找对软件包并核对系统。

<a name="example-hp"></a>

**Same action · 同一步操作**　`Studio 14` → `Driver 14B`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png" width="49%" align="top" alt="HP · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png" width="49%" align="top" alt="HP · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png" width="100%" align="top" alt="HP · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png" width="100%" align="top" alt="HP · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-hp)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Device support**
>
> Identify the matching driver package for your notebook.

**Base example · 基础示例**　`Studio 14` → `Driver 14B`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio 13
Studio 14
14
System · Desktop OS 5
Driver 14B
Compatible with Studio 14
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/hp/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hp-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L45)

**Visual reference · 视觉参考**　White backgrounds and one electric blue signal give a device lookup clear priority.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　蓝色查询入口先确认设备和系统，切换型号时清除旧下载项。

**Same action · 同一步操作**　`Studio 14` → `Driver 14B`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio 14
Desktop OS 5
Driver 14B
Studio 13
Studio 14
14
System · Desktop OS 5
Driver 14B
Compatible with Studio 14
Verify package
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/hp/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hp-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L69)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A technician needs the driver for a visually similar laptop with a different model number.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#hp`

Reset before each trial. Keep the steps within a trial together. Open **Installation notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Installation notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　核对十三代驱动，改选十四代，确认系统和包编号，切回检查旧值。

`Verify package` → `Studio 14` → `Studio 13`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L36)

**Separate trial · 重置后另试**

**UX.md**　`Verify package` → `13 → 13A`　·　Undo / 返回　`Close package check`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio 13
Studio 14
13
System · Desktop OS 5
Driver 13A
Compatible with Studio 13
Close package check
13 → 13A
Desktop OS 5 · Matching package
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Attach the blue lookup action to model and OS together. A detected device may prefill them, but a manual change retires its downloads.

设备和系统共同决定下载，手动换机清空旧结果。

Accept a model name or identifier, then show the matched product and operating system above relevant resources.

**Trade-off · 取舍**　A single generic download list mixes incompatible revisions.

**Check in your project · 项目验收**　Change the matched model and verify stale downloads clear before new ones appear.

**Study prompt · 用户验证**　For peripheral firmware include hardware revision. Ask which package someone would download after switching twice.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Ghost](https://github.com/Billy775326/frontend-md/wiki/Example-ghost) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-hp) · [IBM →](https://github.com/Billy775326/frontend-md/wiki/Example-ibm)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/hp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L877) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

[↑ Compare · 返回对照图](#user-content-example-hp)
