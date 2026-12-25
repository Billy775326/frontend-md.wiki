**Mercury · 待处理发票审核**

**Review incoming invoices**　Isolate the ambiguous first glyph at document scale. Refresh only the extracted character after correction, preserving the original scan. 把原件与识别值容易混淆的首字符放大核对，更正只影响识别侧。

[Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　扫描件和识别结果在首字符上有出入。校正后指出哪些数据改变，原件是否保留。

<a name="example-mercury"></a>

**Same action · 同一步操作**　`Correct reference` → `Reference matched`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png" width="49%" align="top" alt="Mercury · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png" width="49%" align="top" alt="Mercury · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design.png" width="100%" align="top" alt="Mercury · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mercury-design-ux.png" width="100%" align="top" alt="Mercury · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-mercury)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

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

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mercury/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mercury-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/finance.js#L67)

**Visual reference · 视觉参考**　Deep violet framing transitions into pale detail surfaces suited to reading documents.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　浅色区并排发票和识别结果，字段定位原文，更正时保留原件。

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

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/finance/mercury/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mercury-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/finance.js#L97)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A bookkeeper comparing an OCR result to an invoice needs to fix just the first character.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mercury`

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

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Selection and detail · 选中与详情](https://github.com/Billy775326/frontend-md/blob/main/patterns/layout/inspector.md)　Let each extracted field reveal the matching invoice region. On small screens alternate field and crop, keeping the correction draft through both views.

识别字段定位发票原文，窄屏往返保留更正草稿。

Put the invoice beside extracted values, with a link from each field to its source line.

**Trade-off · 取舍**　A summary total alone cannot expose a misread reference.

**Check in your project · 项目验收**　Correct one extracted value and confirm the source image and other fields remain unchanged.

**Study prompt · 用户验证**　For receipt capture keep originals immutable. Have someone read the full ID aloud and note letter versus digit substitutions.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Mastercard](https://github.com/Billy775326/frontend-md/wiki/Example-mastercard) · [Fintech & Crypto · 金融与加密货币](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#user-content-example-mercury) · [NerdWallet →](https://github.com/Billy775326/frontend-md/wiki/Example-nerdwallet)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/finance/mercury.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L717) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

[↑ Compare · 返回对照图](#user-content-example-mercury)
