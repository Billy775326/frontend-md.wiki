[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Apple · 产品配置选择

**Compare product configurations**

**给参与者的任务**　选一台容量为基础款两倍的设备，检查背面再复核。回到展台后选项还在吗？发生了购买吗？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　Choose 512 GB, inspect the finish, open the review and return to the gallery. Verify the storage and finish together.

**体验目标**　看外观、比容量、复核选择是同一段体验。切换角度和返回展台不会改变选择，复核也不会创建订单。

Both images show the result of **512 GB**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Choose storage**
>
> Compare storage capacities for the same silver device.

**Base example · 基础示例**　`512 GB` → `512 GB selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Store
Studio　 /　 Gallery
Specifications
Studio
Review configuration
STUDIO　 /　 SILVER
Choose storage
One display. Two capacities.
View silver finish
256 GB
512 GB
512 GB selected · Silver
Silver aluminum and the same display in both configurations.
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/apple-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/apple/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/apple.js#L1)

[![Apple · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design.png)

**Visual reference · 视觉参考**　Alternating light and dark photographic panels frame a product with a small floating bar.

## DESIGN.md + UX.md

Compare storage without repeating shared finishes and screen specifications. Keep the chosen capacity next to its relative size. 仅对比存储容量，屏幕和银色外观合并为共同项，选择变化时更新高亮。

**Same action · 同一步操作**　`512 GB` → `512 GB selected`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Store
Studio　 /　 Gallery
Specifications
Studio
512 GB · Silver
Review configuration
STUDIO　 /　 SILVER
Choose storage
One display. Two capacities.
View silver finish
256 GB
512 GB
512 GB selected · Silver
Compare storage
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/apple-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/apple/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/journeys/apple.js#L1)

[![Apple · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/apple-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#apple`

Reset before each trial. Keep the steps within a trial together. Open **Specifications** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Specifications**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　选 512 GB，查看两档的差异，切到背面后复核配置。返回时验证机身角度、银色和容量都保留。

**Separate trial · 重置后另试**

**UX.md**　`Compare storage` → `Twice the space`　·　Undo / 返回　`Close storage comparison`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Store
Studio　 /　 Gallery
Specifications
Studio
256 GB · Silver
Review configuration
STUDIO　 /　 SILVER
Choose storage
One display. Two capacities.
View silver finish
256 GB
512 GB
256 GB selected · Silver
Close storage comparison
256 GB · Base
512 GB · Twice the space
Same display and silver finish
~~~

</details>

## Review · 设计评审

Keep the current configuration in a concise bar. Align only changed specifications when comparing two variants.

**Trade-off · 取舍**　Full-screen images for every option force repeated scrolling to verify choices.

**Check in your project · 项目验收**　Change storage and return to the gallery. The bar retains the selected capacity and matching summary.

**Study prompt · 用户验证**　Ask someone to pick twice the base storage, inspect the rear enclosure and return from review. Ask them to recall their choices before scrolling. Observe repeated trips to the selector, wrong-capacity reviews and whether they thought an order had been placed.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/apple.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L853) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← Al Jazeera](https://github.com/Billy775326/frontend-md/wiki/Example-aljazeera) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [DJI →](https://github.com/Billy775326/frontend-md/wiki/Example-dji)
