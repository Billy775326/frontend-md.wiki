**Renault · 选装组合配置**

**Build a compatible option set**　Show the conflicting wheel sets before the replacement prompt. Mark the installed set explicitly and let cancellation preserve it. 在确认前对齐两套餐件轮径，明确哪一项会被替换，取消后仍显示原厂运动轮。

[Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　想试旅行套件，但暂不更换现有轮组。取消这次尝试后车上装的是哪套？

<a name="example-renault"></a>

**Same action · 同一步操作**　`Choose touring` → `Replace sport wheels?`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design.png" width="49%" align="top" alt="Renault · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png" width="49%" align="top" alt="Renault · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design.png" width="100%" align="top" alt="Renault · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png" width="100%" align="top" alt="Renault · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-renault)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Build your package**
>
> Check the wheel change included with an alternative equipment pack.

**Base example · 基础示例**　`Choose touring` → `Replace sport wheels?`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
City edition
Current · Sport
19 in sport wheels
Replace sport wheels?
Touring includes 17 in wheels.
Cancel replacement
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/renault/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/renault-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L56)

**Visual reference · 视觉参考**　A black-and-white base with sharp yellow emphasis gives selected packages a distinct signal.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　黄色标记已选套件，冲突先预览替换范围，取消后保留原组合。

**Same action · 同一步操作**　`Choose touring` → `Replace sport wheels?`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Proposed wheel change · awaiting decision
19 in
17 in
Compare wheel sets
Only one set fits
City edition
Current · Sport
19 in sport wheels
Replace sport wheels?
Touring includes 17 in wheels.
Cancel replacement
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/renault/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/renault-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L92)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A configurator user needs to understand what the touring package would replace before committing.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#renault`

Reset before each trial. Keep the steps within a trial together. Open **Package details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Package details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　选择旅行套件，比较轮组，取消替换后检查运动轮组仍在。

`Choose touring` → `Compare wheel sets` → `Cancel replacement`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/automotive.js#L46)

**Separate trial · 重置后另试**

**UX.md**　`Compare wheel sets` → `Sport · Installed`　·　Undo / 返回　`Hide comparison`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide comparison
Only one set fits
Package | Wheels
Sport · Installed | 19 in
Touring · Proposed | 17 in
City edition
Current · Sport
19 in sport wheels
Choose touring
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Review before acting · 操作前复核](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/review.md)　Show the replacement beside the yellow package selection before changing it. If several packages conflict, review the entire removal list together.

黄色选项旁预告替换，多项冲突集中核对移除范围。

Show dependencies next to each package and preview any displaced options before accepting a change.

**Trade-off · 取舍**　Silently deselecting incompatible extras makes the summary unpredictable.

**Check in your project · 项目验收**　Choose conflicting packages and cancel the replacement. The earlier configuration remains unchanged.

**Study prompt · 用户验证**　For hardware bundles identify incompatible parts before changing the basket. Ask which set is installed and which was proposed.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Lamborghini](https://github.com/Billy775326/frontend-md/wiki/Example-lamborghini) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#user-content-example-renault) · [Tesla →](https://github.com/Billy775326/frontend-md/wiki/Example-tesla)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/renault.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1053) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

[↑ Compare · 返回对照图](#user-content-example-renault)
