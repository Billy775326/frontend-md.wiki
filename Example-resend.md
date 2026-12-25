**Resend · 邮件投递追踪**

**Trace an email delivery**　Preview the retry envelope using the message ID. Remove delivered addresses and distinguish a queued attempt from a confirmed delivery. 按邮件编号预览实际重发名单，剔除已成功收件人，排队后仍待确认。

[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　两位收件人中只有一位需要重发。现在他已经收到邮件了吗？另一位经历了几次投递？

<a name="example-resend"></a>

**Same action · 同一步操作**　`Retry failed recipient` → `Attempt 2 queued`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png" width="49%" align="top" alt="Resend · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png" width="49%" align="top" alt="Resend · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png" width="100%" align="top" alt="Resend · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png" width="100%" align="top" alt="Resend · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-resend)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/resend/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/resend-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L133)

**Visual reference · 视觉参考**　Off-white text on black separates compact technical records from a restrained editorial heading.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色事件流按邮件标识归组，重发前仅列失败收件人。

**Same action · 同一步操作**　`Retry failed recipient` → `Attempt 2 queued`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Message #88
2 recipients
Recipient | Status | Attempts
a@example.org | Delivered | 1
b@example.org | Queued | 2
Delivered
1 recipient
Queued
1 recipient
Message
#88
Attempt 2 queued · b@example.org only
Replay delivery
Preview retry list
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/productivity/resend/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/resend-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/productivity.js#L160)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A sender must retry a failed address without sending a duplicate to the successful recipient.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#resend`

Reset before each trial. Keep the steps within a trial together. Open **Message details** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Message details**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先预览重试名单，再重试失败地址，重放后核对成功地址的次数。

`Preview retry list` → `Retry failed recipient` → `Replay delivery`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/productivity.js#L102)

**Separate trial · 重置后另试**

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Retry boundary · 重试范围](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/retry.md)　Place resend beside failed recipients inside the dark message trail. A revised body needs a new send review even for that same subset.

重发限失败收件人，正文有变则重新复核发送。

Show an ordered event trail under the message ID. Put a deliberate resend decision beside the recipient list.

**Trade-off · 取舍**　A repeated send icon beside every event suggests each event is a separate email.

**Check in your project · 项目验收**　Inspect a bounced recipient among delivered recipients and verify the retry scope excludes delivered addresses.

**Study prompt · 用户验证**　For notification delivery key attempts by recipient. Ask whether queued means delivered and who received a second attempt.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Notion](https://github.com/Billy775326/frontend-md/wiki/Example-notion) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#user-content-example-resend) · [SAP →](https://github.com/Billy775326/frontend-md/wiki/Example-sap)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/resend.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L573) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

[↑ Compare · 返回对照图](#user-content-example-resend)
