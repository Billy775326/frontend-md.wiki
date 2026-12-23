[Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Renault · 选装组合配置

**Build a compatible option set**

黄色标记已选套件，冲突先预览替换范围，取消后保留原组合。

## 1. Before · 模拟反例

Option replacement has no warning · 套件替换没有冲突提示

![Renault · Option replacement has no warning](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-before.png)

## 2. Layout · 界面设计

A black-and-white base with sharp yellow emphasis gives selected packages a distinct signal.

Show dependencies next to each package and preview any displaced options before accepting a change.

![Renault · Choose touring](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Choose touring` → `Replace sport wheels?`

![Renault · Replace sport wheels?](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/renault-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　Silently deselecting incompatible extras makes the summary unpredictable.

**Check in your project · 项目验收**　Choose conflicting packages and cancel the replacement. The earlier configuration remains unchanged.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/renault.md) · [04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
