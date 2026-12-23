**保存与恢复**以一条监测任务为例，展示保存失败、重试、移入回收站与恢复记录的过程。

[中文首页](https://github.com/Billy775326/frontend-md/wiki/Home-zh-CN) · [English](https://github.com/Billy775326/frontend-md/wiki/UX) · [UI 布局对照](https://github.com/Billy775326/frontend-md/wiki/UI-zh-CN) · [全部案例](https://github.com/Billy775326/frontend-md/wiki/Gallery)

打开[离线示例](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)，切换到 **Linear · 审阅**，搜索“移动端”，选择“移动端客服回答”。记住这条任务的编号 **#3**。操作期间请保持页面打开，刷新会重置示例数据。

## 1. 保存失败，保留草稿

勾选页面底部的“模拟下一次保存失败”，点击“重命名”，输入 `移动端客服回答复核` 并保存。示例在写入前模拟一次明确失败。编辑框保持打开，错误提示紧邻字段，焦点回到输入框。

<details>
<summary>点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/retry-zh.png" width="65%" alt="保存失败，重命名输入框保留移动端客服回答复核，并提示再次保存"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/retry-zh.png" width="100%" alt="保存失败，重命名输入框保留移动端客服回答复核，并提示再次保存"></picture>

[打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/retry-zh.png)

</details>

**再试一步**　按 Esc，在放弃修改的确认框里选择“取消”。刚刚输入的草稿应该还在。未做修改时退出，无需确认。

## 2. 再次保存，核对任务编号

再次点击“保存”。核对成功提示和详情区里的编号都是 **#3**，列表和详情都显示新名称。搜索仍匹配两条记录，键盘焦点回到修改后的任务。

<details>
<summary>点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/saved-zh.png" width="65%" alt="保存成功提示和右侧详情都显示任务 3，左侧筛选列表仍有两条匹配记录"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/saved-zh.png" width="100%" alt="保存成功提示和右侧详情都显示任务 3，左侧筛选列表仍有两条匹配记录"></picture>

[打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/saved-zh.png)

</details>

**试试另一种情况**　如果把任务名改成 `客服回答复核`，当前筛选会隐藏这条任务。点击“清除搜索并查看已保存任务”找回它，确认编号仍是 #3。

## 3. 移除前说清对象和影响

点击“移至回收站”，核对名称和可恢复期限。先“取消”一次，确认任务没有变化，再次操作并确认移除。

<details>
<summary>点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/confirm-zh.png" width="65%" alt="确认框显示具体任务名，并说明刷新前可以从回收站恢复"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/confirm-zh.png" width="100%" alt="确认框显示具体任务名，并说明刷新前可以从回收站恢复"></picture>

[打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/confirm-zh.png)

</details>

## 4. 从回收站恢复原记录

打开“回收站”，查看任务并选择“恢复”，再点“返回任务”。切换列表会清空搜索条件。找到修改后的任务，确认保留新名称、原编号 #3 和原有顺序。

<details>
<summary>点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/trash-zh.png" width="65%" alt="回收站右侧显示原任务编号、重命名后的标题和恢复按钮"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/trash-zh.png" width="100%" alt="回收站右侧显示原任务编号、重命名后的标题和恢复按钮"></picture>

[打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/trash-zh.png)

</details>

## 对应到 UX.md 的验收条件

| 章节 | 可以观察的结果 |
| --- | --- |
| 05 表单与草稿 | 保存失败保留输入，说明下一步怎么做。 |
| 07 弹窗与焦点 | Esc 一次只退出一层，焦点回到可以继续操作的位置。 |
| 09 错误与恢复 | 明确失败后重试只修改原记录。真实服务端写入结果未知时，先核对原操作。 |
| 11 状态保留 | 编辑保留筛选，恢复保留原标识。 |
| 16 验收 | 同时检查记录、数量和焦点，不能只看成功提示。 |

示例仅使用内存数据，未模拟并发写入或真实远端服务。还可参考[切换记录时的草稿验收用例](https://github.com/Billy775326/frontend-md/blob/main/docs/README.zh-CN.md#把设计选择写成验收用例)。

[中文 UX 规范](https://github.com/Billy775326/frontend-md/blob/main/docs/UX.zh-CN.md) · [浏览器用例](https://github.com/Billy775326/frontend-md/blob/main/tests/queue.mjs) · [截图与恢复检查](https://github.com/Billy775326/frontend-md/blob/main/tests/previews.mjs)
