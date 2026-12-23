[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# HP · 设备支持查询

**Find support for a device**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Device support**
>
> Identify the matching driver package for your notebook.

**Base example · 基础示例**　`Studio 14` → `Driver 14B`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio 13
Studio 14
14
System · Desktop OS 5
Driver 14B
Compatible with Studio 14
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hp-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/hp/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L45)

[![HP · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design.png)

**Visual reference · 视觉参考**　White backgrounds and one electric blue signal give a device lookup clear priority.

## DESIGN.md + UX.md

Tie the package check to model and OS together. Update the package identifier when the model changes so old downloads cannot carry over. 型号与系统共同决定驱动包，换机后复核包名，防止沿用旧下载。

**UX.md**　`Verify package` → `13 → 13A`　·　Undo / 返回　`Close package check`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Studio 13
Studio 14
13
System · Desktop OS 5
Driver 13A
Compatible with Studio 13
Close package check
13 → 13A
Desktop OS 5 · Matching package
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/hp-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/hp/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L69)

[![HP · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/hp-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#hp`

Choose a version and reset before each action. Open **Installation notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Installation notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Accept a model name or identifier, then show the matched product and operating system above relevant resources.

蓝色查询入口先确认设备和系统，切换型号时清除旧下载项。

**Trade-off · 取舍**　A single generic download list mixes incompatible revisions.

**Check in your project · 项目验收**　Change the matched model and verify stale downloads clear before new ones appear.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/hp.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L877) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Ghost](https://github.com/Billy775326/frontend-md/wiki/Example-ghost) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [IBM →](https://github.com/Billy775326/frontend-md/wiki/Example-ibm)
