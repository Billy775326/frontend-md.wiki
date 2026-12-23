[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Warp · 历史命令复用

**Reuse a terminal command**

暖灰终端按命令分块，历史记录先填入编辑区，检查当前路径后再运行。

## 1. Before · 模拟反例

History runs immediately · 历史命令未检查目录就执行

![Warp · History runs immediately](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-before.png)

## 2. Layout · 界面设计

Warm charcoal and clean sans labels distinguish terminal context from dense command output.

Keep command and output in a block. Copy a prior command into an editable prompt showing the current directory.

![Warp · Recall command](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Recall command` → `Awaiting review`

![Warp · Awaiting review](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/warp-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Executing immediately from history could affect a different directory.

**Check in your project · 项目验收**　Recall a command after changing directories. It remains unexecuted and shows the current path.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/warp.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
