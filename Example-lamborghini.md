[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive)

# Lamborghini · 车身涂装预览

**Preview exterior finishes**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/lamborghini/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L1045) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/automotive.js#L48)

## DESIGN.md

**Visual reference · 视觉参考**　A near-black stage isolates illuminated body surfaces and contours.

The main task comes first. **Finish guide** follows below. 主任务在上，相关资料在页面下方。

[![Lamborghini · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design.png)

## DESIGN.md + UX.md

[UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/automotive/lamborghini/UX.md) · [UX interaction · 专属交互](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/automotive.js#L74)

**UX.md**　`Compare paints` → `Fixed lighting`　·　Undo / 返回　`Single car`

Put both finishes under the same studio light for comparison. Leave the selection and camera independent of comparison mode. 在同一机位并排看两种车漆，切换选择不会改变光照或取景。

[![Lamborghini · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/lamborghini-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#lamborghini`

`Glacier blue` → `Blue selected`

Reset the UX version before trying the second image. **UX.md**　`Compare paints` → `Fixed lighting`　·　Undo / 返回　`Single car`

切换到第二版并重置，再按上面的操作复现右图。打开 **Finish guide**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Keep viewing angle and lighting fixed while swapping labeled finishes. Offer a text list alongside swatches.

暗色展台切换涂装时固定光照与视角，色板旁保留名称。

**Trade-off · 取舍**　Moving the camera with every color change confounds finish and reflection.

**Check in your project · 项目验收**　Switch between two finishes and back. The original angle, zoom and selected label return.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/automotive/lamborghini.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Ferrari](https://github.com/Billy775326/frontend-md/wiki/Example-ferrari) · [Automotive · 汽车](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive) · [Renault →](https://github.com/Billy775326/frontend-md/wiki/Example-renault)
