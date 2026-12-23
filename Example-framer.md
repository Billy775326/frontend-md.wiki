[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Framer · 页面断点预览

**Preview layout at different widths**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Canvas width**
>
> Inspect the cover layout between standard device widths.

**Base example · 基础示例**　`Set 624 px` → `624 px · Custom`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Use 800 px
624 px · Custom
North journal
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/framer-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/framer/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L63)

[![Framer · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design.png)

**Visual reference · 视觉参考**　White type and an almost black artboard frame give the specimen visual priority.

## DESIGN.md + UX.md

Measure the actual specimen against its requested width. Keep the ruler outside the artboard so it does not change the measurement. 把标尺放在画板外，对照 800 像素设计宽度，切到非预设值时更新差额。

**UX.md**　`Compare to desktop` → `100% of desktop`　·　Undo / 返回　`Hide ruler`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide ruler
Desktop reference · 800 px
Requested width
100% of desktop
Set 624 px
800 px · Desktop
North journal
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/framer-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/framer/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L56)

[![Framer · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/framer-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#framer`

Choose a version and reset before each action. Open **Viewport notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Viewport notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Put width handles outside the artboard and pair them with an editable pixel value. Keep the active section centered.

黑色画板外放宽度控制，可直接输入非预设宽度并核对标尺。

**Trade-off · 取舍**　Device presets alone miss failures between standard widths.

**Check in your project · 项目验收**　Enter a width between two presets and verify the ruler and actual content width agree.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/framer.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L645) · [12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts)

---

[← Figma](https://github.com/Billy775326/frontend-md/wiki/Example-figma) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [Miro →](https://github.com/Billy775326/frontend-md/wiki/Example-miro)
