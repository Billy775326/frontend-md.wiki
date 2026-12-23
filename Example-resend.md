[Productivity & SaaS · 生产力与 SaaS](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Resend · 邮件投递追踪

**Trace an email delivery**

深色事件流按邮件标识归组，重发前仅列失败收件人。

## 1. Before · 模拟反例

Resend includes delivered mail · 失败重发包含成功收件人

![Resend · Resend includes delivered mail](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-before.png)

## 2. Layout · 界面设计

Off-white text on black separates compact technical records from a restrained editorial heading.

Show an ordered event trail under the message ID. Put a deliberate resend decision beside the recipient list.

![Resend · Retry failed recipient](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Retry failed recipient` → `Attempt 2 queued`

![Resend · Attempt 2 queued](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/resend-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A repeated send icon beside every event suggests each event is a separate email.

**Check in your project · 项目验收**　Inspect a bounced recipient among delivered recipients and verify the retry scope excludes delivered addresses.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/resend.md) · [09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
