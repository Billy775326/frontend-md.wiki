[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)

# Mercury · 待处理发票审核

**Review incoming invoices**

**给参与者的任务**　扫描件和识别结果在首字符上有出入。校正后指出哪些数据改变，原件是否保留。

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A bookkeeper comparing an OCR result to an invoice needs to fix just the first character.

**体验目标**　浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

Both images show the result of **Correct reference**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Invoice review**
>
> Verify extracted invoice fields against the source scan.

**Base example · 基础示例**　`Correct reference` → `Reference matched`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Original · Scan 19
North Studio
Invoice #B102
Total · $640
Extracted fields
#B102
Total · $640
Undo correction
Reference matched
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mercury-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mercury/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L67)

[![Mercury · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png)

**Visual reference · 视觉参考**　Deep violet framing transitions into pale detail surfaces suited to reading documents.

## DESIGN.md + UX.md

Isolate the ambiguous first glyph at document scale. Refresh only the extracted character after correction, preserving the original scan. 把原件与识别值容易混淆的首字符放大核对，更正只影响识别侧。

**Same action · 同一步操作**　`Correct reference` → `Reference matched`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Compare with Scan 19
B102 matches the document
Total remains $640
Magnify first character
Original · Scan 19
North Studio
Invoice #B102
Total · $640
Extracted fields
#B102
Total · $640
Undo correction
Reference matched
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mercury-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mercury/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L97)

[![Mercury · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mercury`

Reset before each trial. Keep the steps within a trial together. Open **Invoice notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Invoice notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　放大首字符，更正编号，再撤销并核对扫描件保持原样。

`Magnify first character` → `Correct reference` → `Undo correction`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/finance.js#L49)

**Separate trial · 重置后另试**

**UX.md**　`Magnify first character` → `Scan · B`　·　Undo / 返回　`Fit reference`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Fit reference
Mismatch
Scan · B
Extracted · 8
Original · Scan 19
North Studio
Invoice #B102
Total · $640
Extracted fields
#8102
Total · $640
Correct reference
Check first character
~~~

</details>

## Review · 设计评审

Put the invoice beside extracted values, with a link from each field to its source line.

**Trade-off · 取舍**　A summary total alone cannot expose a misread reference.

**Check in your project · 项目验收**　Correct one extracted value and confirm the source image and other fields remain unchanged.

**Study prompt · 用户验证**　For receipt capture keep originals immutable. Have someone read the full ID aloud and note letter versus digit substitutions.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/mercury.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L717) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Mastercard](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance) · [NerdWallet →](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet)
