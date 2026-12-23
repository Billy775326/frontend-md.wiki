[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# GitBook · 版本化文档查阅

**Navigate versioned documentation**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Developer guide**
>
> Plan a recurring import using the documentation for your version.

**Base example · 基础示例**　`Version 1` → `Unavailable in v1`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Version 2
Version 1
Guide / Imports / Scheduled runs
Unavailable in v1
This topic was added in v2.
Return to v2
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitbook-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/gitbook/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L51)

[![GitBook · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design.png)

**Visual reference · 视觉参考**　White paper and a small orange emphasis favor a single reading path.

## DESIGN.md + UX.md

Open the nearest shared parent when a version lacks the topic. Keep the requested path so returning to v2 can recover the example. 旧版缺页时查看最近的共有父级，返回新版仍定位到原章节。

**UX.md**　`Open Imports overview` → `Imports overview · v2`　·　Undo / 返回　`Return to topic`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Version 2
Version 1
Imports overview · v2
Guide / Imports / Scheduled runs
Return to topic
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/gitbook-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/gitbook/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L61)

[![GitBook · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/gitbook-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#gitbook`

Choose a version and reset before each action. Open **Related guides** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Related guides**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the documentation version beside the page title. Link to the equivalent section when it exists.

白色阅读区固定版本，旧版缺少章节时说明并返回最近父级。

**Trade-off · 取舍**　Sending every version change to the home page loses the reader's task.

**Check in your project · 项目验收**　Select a version missing the current topic. Explain the gap and offer the nearest parent.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/gitbook.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L517) · [02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation)

---

[← Gamma](https://github.com/Billy775326/frontend-md/wiki/Example-gamma) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [Intercom →](https://github.com/Billy775326/frontend-md/wiki/Example-intercom)
