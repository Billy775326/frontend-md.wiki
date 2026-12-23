[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure)

# Netlify · 站点预览验收

**Review a site preview**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Site previews**
>
> Review a saved edition while a new build completes.

**Base example · 基础示例**　`Finish newer build` → `Build 42 ready`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Edition 41
Pinned · Build 41
Field notes
Build 42 ready · Your preview stays on 41.
Replay build
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/netlify-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/netlify/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/infrastructure.js#L120)

[![Netlify · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design.png)

**Visual reference · 视觉参考**　Large rounded white stages frame content, with cyan reserved for the strongest action.

## DESIGN.md + UX.md

Record review notes against build 41. A newer build may announce readiness but must never inherit a draft for the older preview. 验收意见绑定固定的构建 41，新构建就绪时不迁移草稿。

**UX.md**　`Annotate build 41` → `Review for #41`　·　Undo / 返回　`Hide review note`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Edition 41
Pinned · Build 41
Field notes
Finish newer build
Hide review note
Review for #41 ·
Local draft · Edition 41
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/netlify-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/infrastructure/netlify/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/infrastructure.js#L148)

[![Netlify · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/netlify-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#netlify`

Choose a version and reset before each action. Open **Build context** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Build context**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show a preview and its build status together. Open the selected preview in a separate tab with its version visible.

白色预览区固定构建版本，出现新构建也不替换正在验收的页面。

**Trade-off · 取舍**　A global latest link can replace the build under review.

**Check in your project · 项目验收**　Finish a newer build while reviewing an older one. The active preview remains pinned.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/netlify.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L413) · [11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention)

---

[← MongoDB](https://github.com/Billy775326/frontend-md/wiki/Example-mongodb) · [Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [Oracle →](https://github.com/Billy775326/frontend-md/wiki/Example-oracle)
