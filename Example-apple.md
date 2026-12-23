[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Apple · 产品配置选择

**Compare product configurations**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Choose storage**
>
> Compare storage capacities for the same silver device.

**Base example · 基础示例**　`512 GB` → `512 GB selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio
Storage
256 GB
512 GB
512 GB selected · Silver
Same screen and finish
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/apple-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/apple/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L26)

[![Apple · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png)

**Visual reference · 视觉参考**　Alternating light and dark photographic panels frame a product with a small floating bar.

## DESIGN.md + UX.md

Compare storage without repeating shared finishes and screen specifications. Keep the chosen capacity next to its relative size. 仅对比存储容量，屏幕和银色外观合并为共同项，选择变化时更新高亮。

**UX.md**　`Compare storage` → `Twice the space`　·　Undo / 返回　`Close storage comparison`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio
Storage
256 GB
512 GB
256 GB selected · Silver
Same screen and finish
Close storage comparison
Storage | Relative capacity
256 GB | Base
512 GB | Twice the space
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/apple-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/apple/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L29)

[![Apple · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#apple`

Choose a version and reset before each action. Open **Specifications** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Specifications**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the current configuration in a concise bar. Align only changed specifications when comparing two variants.

交替明暗展台保留悬浮配置摘要，对比时优先显示差异规格。

**Trade-off · 取舍**　Full-screen images for every option force repeated scrolling to verify choices.

**Check in your project · 项目验收**　Change storage and return to the gallery. The bar retains the selected capacity and matching summary.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/apple.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L853) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Al Jazeera](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [DJI →](https://github.com/Billy775326/frontend-md/wiki/Example-dji)
