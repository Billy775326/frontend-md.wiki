[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise)

# McKinsey · 研究图表核验

**Inspect a research exhibit**

**给参与者的任务**　把季度报告中的混合办公比例换成团队数。你依据的样本有多大？

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

**User journey · 用户旅程**　An executive needs to verify a percentage in a quarterly report against the sample size.

**体验目标**　轻量大标题引入报告，编号图表就近展示口径与来源，返回时保留时期。

Both images show the result of **View exhibit data**. 两版在同一步截图，其他操作见下方试走路径。

## DESIGN.md

> **Changing patterns of work**
>
> Examine how a sample workforce divides time between home and the office.

**Base example · 基础示例**　`View exhibit data` → `Survey responses`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
REPORT / EXHIBIT 03 / Q2
Hybrid teams accounted for the largest group.
Survey responses | Teams
Hybrid | 48
On-site | 32
Remote | 20
Return to chart
Illustrative sample · 100 teams
~~~

</details>

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mckinsey-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/mckinsey/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/enterprise.js#L17)

[![McKinsey · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design.png)

**Visual reference · 视觉参考**　Light oversized headings and expansive photography introduce long editorial arguments.

## DESIGN.md + UX.md

Pair the numbered exhibit with its sample base. Convert shares to counts without detaching the data from the quarter and report. 在第 03 号图表旁按同一季度换算团队数，保留分母与调查口径。

**Same action · 同一步操作**　`View exhibit data` → `Survey responses`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hybrid teams
48 / 100
Q2 survey
Show team counts
Q2 · 100 teams
REPORT / EXHIBIT 03 / Q2
Hybrid teams accounted for the largest group.
Survey responses | Teams
Hybrid | 48
On-site | 32
Remote | 20
Return to chart
Illustrative sample · 100 teams
~~~

</details>

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/mckinsey-design-ux.png) · [UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/enterprise/mckinsey/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/enterprise.js#L11)

[![McKinsey · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/mckinsey-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#mckinsey`

Reset before each trial. Keep the steps within a trial together. Open **Methodology** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Methodology**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　显示团队数，打开图表数据，回到图表检查报告季度。

`Show team counts` → `View exhibit data` → `Return to chart`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/enterprise.js#L10)

**Separate trial · 重置后另试**

**UX.md**　`Show team counts` → `48 hybrid teams`　·　Undo / 返回　`Hide counts`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Hide counts
Q2 · 100 teams
48 hybrid teams
32 on-site
20 remote
REPORT / EXHIBIT 03 / Q2
Hybrid teams accounted for the largest group.
Hybrid
48%
On-site
32%
Remote
20%
View exhibit data
Illustrative sample · 100 teams
~~~

</details>

## Review · 设计评审

Pair each exhibit with a numbered reference, method and source. Offer an accessible data view within the article.

**Trade-off · 取舍**　A standalone slide gallery divorces figures from their assumptions.

**Check in your project · 项目验收**　Open the third exhibit's data view and return to its associated claim with the same period selected.

**Study prompt · 用户验证**　For survey summaries expose weighted bases separately. Ask how many hybrid teams were actually represented.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/enterprise/mckinsey.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L997) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Deloitte](https://github.com/Billy775326/frontend-md/wiki/Example-deloitte) · [Enterprise & Consulting · 企业与咨询](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise) · [Palantir →](https://github.com/Billy775326/frontend-md/wiki/Example-palantir)
