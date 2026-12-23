[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative)

# Miro · 白板投票主持

**Facilitate a board vote**

**给参与者的任务**　给想法 B 一票，再把它移到首位。收回一票以后，A 和 B 各有几票？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　A workshop host needs a vote to follow an idea even after cards trade places.

**体验目标**　亮黄会话栏显示余票，投票绑定白板对象，移动后票数不变。

Both images show the result of **Move idea B**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Workshop vote**
>
> Arrange suggestions after the first round of team voting.

**Base example · 基础示例**　`Move idea B` → `now in slot 1`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Round 01 · 2 votes left
Undo move
Slot 1
B · 4 votes
Better search
Slot 2
A · 1 vote
Quick export
B · 4 votes now in slot 1
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/miro-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/miro/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/creative.js#L74)

[![Miro · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design.png)

**Visual reference · 视觉参考**　Canary yellow stands out naturally from the open white workspace.

## DESIGN.md + UX.md

Tie each ballot to the idea ID. Moving B changes only its slot, while undoing the vote returns exactly one credit. 投票绑定想法 B，移动位置不丢票，撤票时返还一次额度。

**Same action · 同一步操作**　`Move idea B` → `now in slot 1`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
B
4 votes
A
1 votes
Vote for B
Better search · Idea B
Round 01 · 2 votes left
Undo move
Slot 1
B · 4 votes
Better search
Slot 2
A · 1 vote
Quick export
B · 4 votes now in slot 1
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/miro-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/creative/miro/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/creative.js#L72)

[![Miro · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/miro-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#miro`

Reset before each trial. Keep the steps within a trial together. Open **Facilitator notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Facilitator notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　投给 B，移到第一格，撤回一票再还原布局，核对票没有留在位置上。

`Vote for B` → `Move idea B` → `Withdraw vote` → `Undo move`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/creative.js#L64)

**Separate trial · 重置后另试**

**UX.md**　`Vote for B` → `B · 5 votes`　·　Undo / 返回　`Withdraw vote`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Withdraw vote
Better search · Idea B
Round 01 · 1 vote left
Move idea B
Slot 1
A · 1 vote
Quick export
Slot 2
B · 5 votes
Better search
Move an idea without losing its votes.
~~~

</details>

## Review · 设计评审

Pin a session strip with time and remaining votes. Put vote controls on eligible objects with keyboard alternatives.

**Trade-off · 取舍**　A detached ballot of object names loses spatial meaning.

**Check in your project · 项目验收**　Move an object during voting. Its tally follows it and remaining votes stay accurate.

**Study prompt · 用户验证**　For priority boards identify the proposal separately from its rank. Count votes assigned to A by mistake.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/creative/miro.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L653) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Framer](https://github.com/Billy775326/frontend-md/wiki/Example-framer) · [Design & Creative Tools · 设计与创意工具](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative) · [Sketch →](https://github.com/Billy775326/frontend-md/wiki/Example-sketch)
