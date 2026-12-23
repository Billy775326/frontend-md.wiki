[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity)

# Resend · 邮件投递追踪

**Trace an email delivery**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/resend/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L573) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/productivity.js#L145)

## DESIGN.md

**Visual reference · 视觉参考**　Off-white text on black separates compact technical records from a restrained editorial heading.

The main task comes first. **Message details** follows below. 主任务在上，相关资料在页面下方。

[![Resend · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Message details nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Message details。无匹配时可清除条件，恢复原列表。

[![Resend · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#resend`

`Retry failed recipient` → `Attempt 2 queued`

Open **Message details** and press Esc to return. In the UX version, inspect **Subject** alongside your work. Try **Focus** to hide the panel.

打开 **Message details**，按 Esc 返回。切到第二版，可在工作区旁核对 **Subject**，再点 **Focus** 收起资料区。

## Review · 设计评审

Show an ordered event trail under the message ID. Put a deliberate resend decision beside the recipient list.

深色事件流按邮件标识归组，重发前仅列失败收件人。

**Trade-off · 取舍**　A repeated send icon beside every event suggests each event is a separate email.

**Check in your project · 项目验收**　Inspect a bounced recipient among delivered recipients and verify the retry scope excludes delivered addresses.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/resend.md) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery)

---

[← Notion](https://github.com/Billy775326/frontend-md/wiki/Example-notion) · [Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [SAP →](https://github.com/Billy775326/frontend-md/wiki/Example-sap)
