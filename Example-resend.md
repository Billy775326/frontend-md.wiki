[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Resend · 邮件投递追踪

**Trace an email delivery**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

## DESIGN.md

> **Delivery events**
>
> Investigate a partial delivery and retry only the failed address.

**Base example · 基础示例**　`Retry failed recipient` → `Attempt 2 queued`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Message #88
2 recipients
Recipient | Status | Attempts
a@example.org | Delivered | 1
b@example.org | Queued | 2
Attempt 2 queued · b@example.org only
Replay delivery
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/resend-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/resend/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L145)

[![Resend · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png)

**Visual reference · 视觉参考**　Off-white text on black separates compact technical records from a restrained editorial heading.

## DESIGN.md + UX.md

Preview the retry envelope using the message ID. Remove delivered addresses and distinguish a queued attempt from a confirmed delivery. 按邮件编号预览实际重发名单，剔除已成功收件人，排队后仍待确认。

**UX.md**　`Preview retry list` → `1 eligible · b@example.org`　·　Undo / 返回　`Close list`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Message #88
2 recipients
Recipient | Status | Attempts
a@example.org | Delivered | 1
b@example.org | Bounced | 1
Retry failed recipient
Close list
Message #881 eligible · b@example.org
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/resend-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/resend/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L175)

[![Resend · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#resend`

Choose a version and reset before each action. Open **Message details** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Show an ordered event trail under the message ID. Put a deliberate resend decision beside the recipient list.

深色事件流按邮件标识归组，重发前仅列失败收件人。

**Trade-off · 取舍**　A repeated send icon beside every event suggests each event is a separate email.

**Check in your project · 项目验收**　Inspect a bounced recipient among delivered recipients and verify the retry scope excludes delivered addresses.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/resend.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L573) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

---

[← Notion](https://github.com/Billy775326/frontend-md/wiki/Example-notion) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [SAP →](https://github.com/Billy775326/frontend-md/wiki/Example-sap)
