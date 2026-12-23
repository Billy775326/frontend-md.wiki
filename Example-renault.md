[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# Renault · 选装组合配置

**Build a compatible option set**

**给参与者的任务**　想试旅行套件，但暂不更换现有轮组。取消这次尝试后车上装的是哪套？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A configurator user needs to understand what the touring package would replace before committing.

**体验目标**　黄色标记已选套件，冲突先预览替换范围，取消后保留原组合。

Both images show the result of **Choose touring**. 两版在同一步截图，其他操作见下方试走路径。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/renault-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/renault/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L56)

[![Renault · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design.png)

**Visual reference · 视觉参考**　A black-and-white base with sharp yellow emphasis gives selected packages a distinct signal.

## DESIGN.md + UX.md

Show the conflicting wheel sets before the replacement prompt. Mark the installed set explicitly and let cancellation preserve it. 在确认前对齐两套餐件轮径，明确哪一项会被替换，取消后仍显示原厂运动轮。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/renault-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/renault/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L92)

[![Renault · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#renault`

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

## Review · 设计评审

Show dependencies next to each package and preview any displaced options before accepting a change.

**Trade-off · 取舍**　Silently deselecting incompatible extras makes the summary unpredictable.

**Check in your project · 项目验收**　Choose conflicting packages and cancel the replacement. The earlier configuration remains unchanged.

**Study prompt · 用户验证**　For hardware bundles identify incompatible parts before changing the basket. Ask which set is installed and which was proposed.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/renault.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1053) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Lamborghini](https://github.com/Billy775326/frontend-md/wiki/Example-lamborghini) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [Tesla →](https://github.com/Billy775326/frontend-md/wiki/Example-tesla)
