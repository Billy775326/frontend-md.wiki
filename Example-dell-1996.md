[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro)

# Dell (1996) · 复古产品目录导航

**Navigate an archival catalogue**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Computer directory**
>
> Browse desktop and notebook systems by family or model number.

**Base example · 基础示例**　`Text index` → `Model D-440`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Picture catalogue
1996 collection
Model | Family | Reference
Model D-440 | Desktop | A04
Model N-220 | Notebook | B16
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dell-1996-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/dell-1996/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/retro.js#L1)

[![Dell (1996) · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design.png)

**Visual reference · 视觉参考**　A black frame surrounds flat, differently colored category ribbons reminiscent of early web directories.

## DESIGN.md + UX.md

Make the notebook code a direct keyboard destination from the colored directory. Retain text identification when imagery is unavailable. 在彩色目录里可用键盘直接定位笔记本型号，关闭图片仍可核对分类。

**UX.md**　`Find notebook` → `Notebook matched`　·　Undo / 返回　`Back to directory`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Back to directory
Notebook matched · N-220
Notebook / N-220
Portable systems · 1996 collection
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/dell-1996-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/retro/dell-1996/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/retro.js#L1)

[![Dell (1996) · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/dell-1996-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#dell-1996`

Choose a version and reset before each action. Open **Ordering guide** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Ordering guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep a text index and model identifiers inside the period styling. Stack categories in reading order when space is narrow.

复古色带配文本目录，关闭图片仍可按型号查找和键盘访问。

**Trade-off · 取舍**　An image map would make names unsearchable and keyboard navigation unreliable.

**Check in your project · 项目验收**　Disable images and find a model by keyboard using its text identifier.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/retro/dell-1996.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1069) · [14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility)

---

[Retro Web · 复古网页](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro) · [Nintendo.com (2001) →](https://github.com/Billy775326/frontend-md/wiki/Example-nintendo-2001)
