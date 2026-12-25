**NVIDIA · 性能基准对比**

**Compare benchmark results**　Calculate a frame-rate gap only at matched resolution. Suspend the result while showing why a mixed-resolution ranking would mislead. 同分辨率才显示帧率差，切到 4K 后立即撤下旧差值并说明条件不一致。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　现在可以用帧率直接判断哪台设备更快吗？请找出需要对齐的测试条件。

<a name="example-nvidia"></a>

**Same action · 同一步操作**　`Compare 4K` → `Different resolutions`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png" width="49%" align="top" alt="NVIDIA · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png" width="49%" align="top" alt="NVIDIA · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png" width="100%" align="top" alt="NVIDIA · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png" width="100%" align="top" alt="NVIDIA · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-nvidia)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Benchmark lab**
>
> Check that two systems ran the same workload before comparing frame rates.

**Base example · 基础示例**　`Compare 4K` → `Different resolutions`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio A · 1080p
95 fps
Studio B · 4K
46 fps
Match resolution
Sample workload · High detail
Different resolutions · Ranking paused
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nvidia/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nvidia-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L59)

**Visual reference · 视觉参考**　Black chapter headings introduce white detail areas with a sharp green accent.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　黑色标题下用白底对齐性能条，测试条件不同先标差异再比较。

**Same action · 同一步操作**　`Compare 4K` → `Different resolutions`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio A
1080p
Studio B
4K
Ranking
Paused
Studio A · 1080p
95 fps
Studio B · 4K
46 fps
Match resolution
Sample workload · High detail
Different resolutions · Ranking paused
Calculate FPS gap
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/nvidia/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nvidia-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L84)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A workstation buyer wants to compare frame rates without rewarding a lower resolution.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nvidia`

Reset before each trial. Keep the steps within a trial together. Open **Test setup** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Test setup**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先算差距，切换到不同分辨率，确认排名暂停，再恢复相同条件。

`Calculate FPS gap` → `Compare 4K` → `Match resolution`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L45)

**Separate trial · 重置后另试**

**UX.md**　`Calculate FPS gap` → `9 fps`　·　Undo / 返回　`Hide gap`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio A · 1080p
95 fps
Studio B · 1080p
86 fps
Compare 4K
Sample workload · High detail
Comparable conditions
Hide gap
Studio A leads by 9 fps
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Aligned comparison · 对齐比较](https://github.com/Billy775326/frontend-md/blob/main/patterns/tables/comparison.md)　Keep test conditions beside the bar labels on white. A different test resolution calls for separate groups before reporting a speed ratio.

性能条旁保留测试条件，分辨率不同先分组。

Use aligned bars for a selected workload. Keep resolution, precision and test setup beside results.

**Trade-off · 取舍**　A single victory figure obscures differences in test configuration.

**Check in your project · 项目验收**　Choose two incompatible setups and verify the view flags mismatches before ranking them.

**Study prompt · 用户验证**　For rendering benchmarks require equal quality presets. Count attempted rankings under unmatched conditions.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← IBM](https://github.com/Billy775326/frontend-md/wiki/Example-ibm) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-nvidia) · [Oura →](https://github.com/Billy775326/frontend-md/wiki/Example-oura)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/nvidia.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L893) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-nvidia)
