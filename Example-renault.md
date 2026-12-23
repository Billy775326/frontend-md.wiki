[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# Renault · 选装组合配置

**Build a compatible option set**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/renault-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/renault/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L92)

[![Renault · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#renault`

Choose a version and reset before each action. Open **Package details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Package details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show dependencies next to each package and preview any displaced options before accepting a change.

黄色标记已选套件，冲突先预览替换范围，取消后保留原组合。

**Trade-off · 取舍**　Silently deselecting incompatible extras makes the summary unpredictable.

**Check in your project · 项目验收**　Choose conflicting packages and cancel the replacement. The earlier configuration remains unchanged.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/renault.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1053) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← Lamborghini](https://github.com/Billy775326/frontend-md/wiki/Example-lamborghini) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [Tesla →](https://github.com/Billy775326/frontend-md/wiki/Example-tesla)
