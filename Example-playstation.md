**PlayStation · 游戏版本内容核对**

**Check game edition contents**　Let a buyer focus on edition differences. Preserve hardware selection and explain when the extra content cannot run. 比较版本时隐藏相同内容，切换旧主机后不能把不兼容扩展算成增值内容。

[Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　给上一代主机选版本。哪些内容能用，哪些即使选更贵的版本也无法使用？

<a name="example-playstation"></a>

**Same action · 同一步操作**　`Previous console` → `Expansion unavailable`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png" width="49%" align="top" alt="PlayStation · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png" width="49%" align="top" alt="PlayStation · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design.png" width="100%" align="top" alt="PlayStation · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/playstation-design-ux.png" width="100%" align="top" alt="PlayStation · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-playstation)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Choose an edition**
>
> Check which content is available on your console.

**Base example · 基础示例**　`Previous console` → `Expansion unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Current console
Previous console
Content | Core | Deluxe
Base title | Included | Included
Expansion | — | Unsupported
Expansion unavailable · Requires current console
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/playstation/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/playstation-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L104)

**Visual reference · 视觉参考**　Black, white and saturated blue chapters separate atmosphere from product detail.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　明暗章节间集中对齐平台和版本内容，切换平台解释不可用附加项。

**Same action · 同一步操作**　`Previous console` → `Expansion unavailable`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Edition differences
Current console
Previous console
Content | Core | Deluxe
Base title | Included | Included
Expansion | — | Unsupported
Expansion unavailable · Requires current console
Previous console
Core
Deluxe
Base content
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/media/playstation/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/playstation-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L126)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A returning player wants to know whether a premium edition includes usable content on an older console.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#playstation`

Reset before each trial. Keep the steps within a trial together. Open **Edition guide** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Edition guide**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　只看版本差别，换成旧主机，核对扩展支持情况，再切回。

`Edition differences` → `Previous console` → `Current console`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/media.js#L77)

**Separate trial · 重置后另试**

**UX.md**　`Edition differences` → `Expansion only`　·　Undo / 返回　`Full contents`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Full contents
Expansion only
Current console
Previous console
Content | Core | Deluxe
Expansion | — | Included
Both editions available
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Switching views · 同级视图切换](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/tabs.md)　Keep platform choice above the edition contents across light and dark sections. Flag unavailable add-ons before carrying an edition to a new platform.

平台切换后先说明不可用附加项，再沿用版本。

Use one comparison chapter for platform, included content and upgrade conditions. Keep the chosen edition beside the next action.

**Trade-off · 取舍**　Separate trailers for each edition cannot expose content differences efficiently.

**Check in your project · 项目验收**　Change platform and confirm unavailable editions and their add-ons are explained.

**Study prompt · 用户验证**　For software bundles check host compatibility before upselling. Ask what remains playable without the expansion.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Pinterest](https://github.com/Billy775326/frontend-md/wiki/Example-pinterest) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#user-content-example-playstation) · [SpaceX →](https://github.com/Billy775326/frontend-md/wiki/Example-spacex)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/playstation.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L917) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-playstation)
