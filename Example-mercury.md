[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [UX questions · 按问题查找](https://github.com/Billy775326/frontend-md/wiki/UX-Questions) · [Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)

# Mercury · 待处理发票审核

**Review incoming invoices**

浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

## 1. Before · 模拟反例

Extracted text has no source beside it · 识别字段无法就近核对原件

![Mercury · Extracted text has no source beside it](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-before.png)

## 2. Layout · 界面设计

Deep violet framing transitions into pale detail surfaces suited to reading documents.

Put the invoice beside extracted values, with a link from each field to its source line.

![Mercury · Correct reference](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-ui.png)

## 3. Interaction · 操作结果

**Try · 试一试**　`Correct reference` → `Reference matched`

![Mercury · Reference matched](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-ux.png)

## Review · 设计评审

**Trade-off · 取舍**　A summary total alone cannot expose a misread reference.

**Check in your project · 项目验收**　Correct one extracted value and confirm the source image and other fields remain unchanged.

The first image illustrates a fictional problem. The demo shows one interaction with sample data. 首图为模拟反例。请在自己的项目中另行验证完整验收条件。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/mercury.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery)
