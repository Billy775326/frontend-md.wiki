[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# NVIDIA · 性能基准对比

**Compare benchmark results**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nvidia-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nvidia/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L95)

[![NVIDIA · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design.png)

**Visual reference · 视觉参考**　Black chapter headings introduce white detail areas with a sharp green accent.

## DESIGN.md + UX.md

Calculate a frame-rate gap only at matched resolution. Suspend the result while showing why a mixed-resolution ranking would mislead. 同分辨率才显示帧率差，切到 4K 后立即撤下旧差值并说明条件不一致。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nvidia-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/nvidia/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L126)

[![NVIDIA · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nvidia-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nvidia`

Choose a version and reset before each action. Open **Test setup** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Test setup**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Use aligned bars for a selected workload. Keep resolution, precision and test setup beside results.

黑色标题下用白底对齐性能条，测试条件不同先标差异再比较。

**Trade-off · 取舍**　A single victory figure obscures differences in test configuration.

**Check in your project · 项目验收**　Choose two incompatible setups and verify the view flags mismatches before ranking them.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/nvidia.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L893) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← IBM](https://github.com/Billy775326/frontend-md/wiki/Example-ibm) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [Oura →](https://github.com/Billy775326/frontend-md/wiki/Example-oura)
