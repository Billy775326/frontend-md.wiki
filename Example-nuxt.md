[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)

# Nuxt · 框架模块选择

**Choose a framework module**

**给参与者的任务**　项目要升级到第四版。哪些模块能一起安装，哪个需要暂缓？给出可以交给维护者的命令。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A maintainer upgrading a site must omit incompatible modules from the install command.

**体验目标**　暗色模块目录先显示兼容性，改变框架版本后解释不可用项并更新安装命令。

Both images show the result of **Nuxt 4**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Module library**
>
> Check the framework version before adding a module.

**Base example · 基础示例**　`Nuxt 4` → `Needs version 3`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Nuxt 3
Nuxt 4
Image tools
Compatible
module add image-tools
Legacy charts
Needs version 3 · Installation unavailable
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nuxt-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/nuxt/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L89)

[![Nuxt · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design.png)

**Visual reference · 视觉参考**　Mint accents and fine outlines separate code windows from a dark module catalogue.

## DESIGN.md + UX.md

Build a single install list from compatible modules. Switching to version 4 must remove the legacy chart from the command and explain why. 按当前框架版本组合可执行命令，切到 4 时移除旧图表模块并保留原因。

**Same action · 同一步操作**　`Nuxt 4` → `Needs version 3`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Compatible modules
1 / 2
Nuxt 4
Nuxt 3
Nuxt 4
Image tools
Compatible
module add image-tools
Legacy charts
Needs version 3 · Installation unavailable
Prepare compatible install
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/nuxt-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/nuxt/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L116)

[![Nuxt · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/nuxt-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#nuxt`

Reset before each trial. Keep the steps within a trial together. Open **Project setup** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Project setup**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　整理可安装模块，换到第四版，核对旧图表为何缺席，再退回。

`Prepare compatible install` → `Nuxt 4` → `Nuxt 3`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L78)

**Separate trial · 重置后另试**

**UX.md**　`Prepare compatible install` → `image-tools legacy-charts`　·　Undo / 返回　`Close install list`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Nuxt 3
Nuxt 4
Image tools
Compatible
module add image-tools
Legacy charts
module add legacy-charts
Close install list
module add image-tools legacy-charts
~~~

</details>

## Review · 设计评审

Expose version compatibility and maintenance status on each result. Put setup commands in the selected module panel.

**Trade-off · 取舍**　A logo wall alone makes unsupported modules appear interchangeable.

**Check in your project · 项目验收**　Change the framework version. Incompatible choices lose their install action and explain why.

**Study prompt · 用户验证**　For extensions match host major versions. Flag any attempt to paste the legacy package into a version four install.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/nuxt.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L253) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection)

---

[← Lovable](https://github.com/Billy775326/frontend-md/wiki/Example-lovable) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [Raycast →](https://github.com/Billy775326/frontend-md/wiki/Example-raycast)
