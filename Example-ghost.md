[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media)

# Ghost · 邮件简报审稿

**Review a newsletter draft**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Weekend dispatch**
>
> Read the opening of the next issue and check a test delivery.

**Base example · 基础示例**　`Send test` → `Preview sent to editor`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
A new walking route
The river path is open again, just in time for spring.
Audience · 1,208 subscribers
Full delivery pending
Preview sent to editor · 1 recipient
Reset test
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ghost-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ghost/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/media.js#L34)

[![Ghost · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design.png)

**Visual reference · 视觉参考**　Bold editorial headings and contrasting slate bands separate reading from compact black actions.

## DESIGN.md + UX.md

Separate test delivery from the subscriber count. Keep the full audience visibly pending after the editor receives the test. 核对测试与正式收件范围，试发后订阅者投递数仍为零。

**UX.md**　`Audit recipients` → `0 of 1,208`　·　Undo / 返回　`Close audit`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
A new walking route
The river path is open again, just in time for spring.
Audience · 1,208 subscribers
Full delivery pending
Send test
Close audit
Audience | Delivered
Editor | 0 of 1
Subscribers | 0 of 1,208
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ghost-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/media/ghost/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/media.js#L49)

[![Ghost · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ghost-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ghost`

Choose a version and reset before each action. Open **Publication** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Publication**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep the reading column clean. Place audience and test delivery in a separate review strip before sending.

正文与发送区分离，测试投递和全量发送显示不同受众与状态。

**Trade-off · 取舍**　An identical button for test and full delivery obscures audience scope.

**Check in your project · 项目验收**　Send a fixture preview to one address. Subscriber delivery remains pending and clearly distinct.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/ghost.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L869) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences)

---

[← DJI](https://github.com/Billy775326/frontend-md/wiki/Example-dji) · [Media & Consumer Tech · 媒体与消费科技](https://github.com/Billy775326/frontend-md/wiki/Gallery-media) · [HP →](https://github.com/Billy775326/frontend-md/wiki/Example-hp)
