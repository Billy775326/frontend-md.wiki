[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Arc · 产品迁移公告

**Publish a product transition letter**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **A letter to our readers**
>
> A guide to taking your reading list with you when the service closes.

**Base example · 基础示例**　`Jump to June` → `June 30`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Our old reading room is closing. Your saved pages can travel with you.
April · Notice
Back to April
June 30 · Migration deadline
Export your list from Settings → Library before the archive closes.
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/arc-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/arc/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L1)

[![Arc · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design.png)

**Visual reference · 视觉参考**　A signature band and scalloped transition introduce a serif letter and timeline.

## DESIGN.md + UX.md

Turn the migration paragraph into a small export checklist. Keep its progress visible while moving between notice and deadline. 把迁移步骤放在信件时间线里，切到截止日期时保留导出路径。

**UX.md**　`Show export steps` → `1 · Open Settings`　·　Undo / 返回　`Close steps`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Our old reading room is closing. Your saved pages can travel with you.
April · Notice
Jump to June
April 8 · Service announcement
Close steps
1 · Open Settings
2 · Choose Library
3 · Export saved pages
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/arc-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/arc/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L1)

[![Arc · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/arc-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#arc`

Choose a version and reset before each action. Open **Reader resources** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Reader resources**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Place dated milestones in the reading path and a migration link beside the relevant deadline.

署名信配时间轴，迁移入口紧邻生效日期，窄屏可直接定位。

**Trade-off · 取舍**　A feature carousel would obscure the effective date.

**Check in your project · 项目验收**　Jump to a milestone on mobile and locate the next action without rereading the introduction.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/arc.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L485) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Basecamp →](https://github.com/Billy775326/frontend-md/wiki/Example-basecamp)
