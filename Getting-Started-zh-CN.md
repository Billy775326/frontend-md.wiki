**快速入门**介绍如何离线运行案例、对照两版设计，以及将交互方案用于自己的项目。

[中文首页](https://github.com/Billy775326/frontend-md/wiki/Home-zh-CN) · [English](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [接入项目](#user-content-project)

## 试用第一个示例

[下载项目压缩包](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip)并解压，用浏览器打开下面的 HTML 文件。示例都用模拟数据，可以离线操作。只想看效果也可以直接读下方图解。

也可从[统一索引](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index)按任务查找。试用[批量休假审批](https://github.com/Billy775326/frontend-md/wiki/Enterprise-zh-CN#user-content-example-days)时，打开 `enterprise/index.html`，切换到中文，搜索“批量休假”，勾选 Ivy，切换两版比较可用动作，再点“仅保留待审批”。

### 1. 同一份草稿，两种页面

打开 `examples/gallery/index.html`，搜索 **Slack**。在 **DESIGN.md** 版的 **Launch plan** 下把回复改成“核对日期”。点击 **DESIGN.md + UX.md**，再点“整页查看”。

<a name="example-slack"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png" width="49%" align="top" alt="Slack · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png" width="49%" align="top" alt="Slack · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png" width="100%" align="top" alt="Slack · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png" width="100%" align="top" alt="Slack · DESIGN.md + UX.md"></picture>

[↑ 回到缩略图](#user-content-example-slack)

</details>

**检查结果**　第一版按顺序展示讨论和回复。第二版在宽屏上并排显示频道、讨论和回复。切换到 **Sprint notes** 时应显示 `Prototype reviewed`。返回 **Launch plan**，确认“核对日期”仍在。点 **Preview channel share** 预览转发到频道的内容，再切换讨论，确认预览自动关闭。[查看完整案例](https://github.com/Billy775326/frontend-md/wiki/Example-slack)

### 2. 模拟一次保存失败

打开 `examples/queue/index.html`，在顶部切换到中文，选择 **Linear · 审阅**。搜索“移动端”，选中“移动端客服回答”，记下任务编号 **#3**。勾选“模拟下一次保存失败”，修改名称并保存。等出现失败提示后再保存一次。

**检查结果**　失败时输入仍在，重试后列表和详情里的新名称一致，编号仍是 **#3**。刷新会重置示例。[跟着图解继续移除和恢复这条记录](https://github.com/Billy775326/frontend-md/wiki/UX-zh-CN)。

### 3. 验证读者是否理解

在图库中点 **5 highlights · 精选**，选择 [Anthropic](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic)。先问“这个研究能说明手机用户的阅读表现吗”。分别体验两版，每次开始前点 Reset。查看第三条引证中的样本限制。再打开第二条引证，重试失败的查询，按 Esc 返回，核对焦点是否回到原句。示例只覆盖桌面阅读，验证理解时还要听读者如何解释适用范围。

### 4. 验证差值是否还成立

在 [Cohere](https://github.com/Billy775326/frontend-md/wiki/Example-cohere) 中先点 **Compare recall**，再切到 **Support tickets**。这里只有一组实验数据，差值应消失。回到 **Product manuals**，差值恢复。试着解释为什么缺测不能记成零分。每套案例都有可以交给参与者的验证问题。

[工作区导航](https://github.com/Billy775326/frontend-md/wiki/Workspace-navigation)演示收起侧栏时如何保留备注与筛选。套用其他案例前，先读案例设计评审中的**控件与适用边界**。

<a name="project"></a>

## 接入自己的项目

先选一条真实业务流程。保留项目已有约定，只合并适用的部分。

| 文件 | 需要写清的决定 |
| --- | --- |
| [DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/DESIGN.md) | 项目已有的布局、字体、色彩和控件有哪些？链接里是监测示例的视觉规范。 |
| [UX.md](https://github.com/Billy775326/frontend-md/blob/main/docs/UX.zh-CN.md) | 成功、取消、失败后，输入、焦点和选中状态分别如何处理？ |
| [docs/ui.md](https://github.com/Billy775326/frontend-md/blob/main/docs/ui.md) | 当前页面的每个动作作用于哪个对象，入口在哪里？可从[空白模板](https://github.com/Billy775326/frontend-md/blob/main/templates/ui.md)开始填。 |
| [AGENTS.md](https://github.com/Billy775326/frontend-md/blob/main/templates/AGENTS.md) | 编程助手动手前读哪些文件，交付时提供哪些验证结果？ |

以任务列表为例。新建放在列表上方，点任务名查看详情。低频的重命名和移除放在详情里。最后用[增删查改检查表](https://github.com/Billy775326/frontend-md/blob/main/docs/UX.zh-CN.md#附录--增删查改覆盖检查)核对是否遗漏操作。

### 可以直接改写的开发请求

> 阅读 DESIGN.md、UX.md 和 docs/ui.md。让操作员筛选任务，打开第二条匹配记录并重命名。模拟一次保存失败后重试，保留输入、筛选条件和记录编号。分别用键盘和窄屏验证，报告最终名称、编号、焦点位置和未验证的部分。

接入真实服务时，还要单独验证权限和写入结果不明时的处理。这里的示例只模拟写入前已经明确的失败。

[看布局对照 →](https://github.com/Billy775326/frontend-md/wiki/UI-zh-CN) · [查看全部分类](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories)
