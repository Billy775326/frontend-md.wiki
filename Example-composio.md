[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Composio · 外部工具接入

**Connect an integration**

深色面板先列目标账号与权限，蓝色连接操作取消后保持未连接。

## 1. Before · 模拟反例

No account or scope review · 授权前看不到账号与范围

![Composio · No account or scope review](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-before.png)

## 2. Layout · 界面设计

A concentrated electric blue accent separates deliberate actions from dark technical panels.

Show the destination account and requested capabilities before connection. Keep a test action beside the confirmed account.

![Composio · Cancel authorization](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Cancel authorization` → `Disconnected`

![Composio · Disconnected](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/composio-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　An instant connect tile obscures which workspace receives access.

**Check in your project · 项目验收**　Cancel authorization, return and verify the integration is still labeled disconnected.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/composio.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
