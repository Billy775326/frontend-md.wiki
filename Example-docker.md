[Backend, Database & DevOps · 后端、数据库与运维](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Docker · 容器镜像选择

**Select a container image**

深色命令区联动平台和标签，切换架构后核对复制的摘要。

## 1. Before · 模拟反例

Command ignores platform · 复制命令没有目标架构

![Docker · Command ignores platform](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-before.png)

## 2. Layout · 界面设计

Off-white surfaces frame contrasting dark bands and mono technical text.

Pair platform and tag selectors with a command preview containing the resolved digest.

![Docker · ARM64](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`ARM64` → `sha256:1f9d`

![Docker · sha256:1f9d](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/docker-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A universal copy command hides architecture differences.

**Check in your project · 项目验收**　Switch from one architecture to another and verify the displayed and copied digest change together.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/infrastructure/docker.md) · [03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
