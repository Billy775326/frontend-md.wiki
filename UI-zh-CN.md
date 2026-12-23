**布局对照**展示同一组监测任务在表格和详情面板中的呈现方式，分别用于比较批次和连续审阅计划。

[中文首页](https://github.com/Billy775326/frontend-md/wiki/Home-zh-CN) · [English](https://github.com/Billy775326/frontend-md/wiki/UI) · [下一页 · UX 交互演示](https://github.com/Billy775326/frontend-md/wiki/UX-zh-CN) · [全部案例](https://github.com/Billy775326/frontend-md/wiki/Gallery)

打开[监测示例](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)，搜索“移动端”会得到两条任务，一条完成了 4 / 12，另一条完成了 8 / 8。判断哪条仍在运行，和连续核对两份监测计划，需要关注的信息不同。

## 横向比较批次

[IBM 风格表格](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/ibm.md)把模型、状态、完成数和时间对齐。任务名已经能打开详情，无需重复放置“进入任务”。新建属于整个列表，放在右上方。重命名和移至回收站只影响一条任务，放在该任务的详情里。

<details>
<summary>点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/compare-zh.png" width="65%" alt="移动端搜索表现完成 4 / 12，移动端客服回答完成 8 / 8，两行的批次信息对齐"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/compare-zh.png" width="100%" alt="移动端搜索表现完成 4 / 12，移动端客服回答完成 8 / 8，两行的批次信息对齐"></picture>

[打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/compare-zh.png)

</details>

**动手验证**　先在列表中找出执行中的任务，点任务名查看暂时不能修改的原因。按 Esc 退出，检查焦点是否回到原任务名。

## 连续审阅计划

切换到 **Linear · 审阅**，选择“移动端客服回答”。[常驻详情布局](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/linear.app.md)让列表留在左侧，右侧显示任务 #3 的监测计划、完成情况和可用操作。

<details>
<summary>点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/review-zh.png" width="65%" alt="左侧选中移动端客服回答，右侧显示任务编号 3、监测计划和操作"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/review-zh.png" width="100%" alt="左侧选中移动端客服回答，右侧显示任务编号 3、监测计划和操作"></picture>

[打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/review-zh.png)

</details>

**动手验证**　在两条任务间切换，核对选中标识、标题、编号和操作一起更新。若主要任务是连续调整状态，也可对照[行内修改方案](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/monday.md)。

## 手机上怎样看详情？

可用宽度不超过 760 个 CSS 像素时，审阅模式改用弹窗，表格模式把字段和标签按记录重排。下图展示 390 像素宽度下的同一条任务。

<details>
<summary>点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/phone-zh.png" width="180" alt="手机弹窗展示任务 3，关闭按钮有清晰的键盘焦点轮廓"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/phone-zh.png" width="390" alt="手机弹窗展示任务 3，关闭按钮有清晰的键盘焦点轮廓"></picture>

[打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/phone-zh.png)

</details>

**动手验证**　按 Enter 打开详情，按 Esc 返回。检查筛选词和原任务焦点是否保留，再分别试试 760 和 761 像素宽度。

[UI 流程原文](https://github.com/Billy775326/frontend-md/blob/main/docs/ui.md) · [视觉规范](https://github.com/Billy775326/frontend-md/blob/main/DESIGN.md) · [本地体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN) · [继续看任务 #3 如何从失败中恢复](https://github.com/Billy775326/frontend-md/wiki/UX-zh-CN)
