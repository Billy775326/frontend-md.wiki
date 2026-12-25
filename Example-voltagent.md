**VoltAgent · 智能体事件排查**

**Inspect agent events**　Isolate the failure line without consuming buffered events. Preserve the pause state and show the newer count while the filter is active. 单独查失败行时保留暂停位置和新事件计数，恢复跟随后仍可切回完整日志。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　你正在读一次超时，后面还有日志到达。读完怎样追上最新事件，期间漏了几条？

<a name="example-voltagent"></a>

**Same action · 同一步操作**　`Pause and inspect` → `3 newer events`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design.png" width="49%" align="top" alt="VoltAgent · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design-ux.png" width="49%" align="top" alt="VoltAgent · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design.png" width="100%" align="top" alt="VoltAgent · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/voltagent-design-ux.png" width="100%" align="top" alt="VoltAgent · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-voltagent)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Live event stream**
>
> Inspect a failed lookup while new events arrive.

**Base example · 基础示例**　`Pause and inspect` → `3 newer events`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
09:12:43   auth     ok
09:12:44   fetch    failed
09:12:45   retry    ok
09:12:44 · fetch failed · timeout
3 newer events · Resume
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/voltagent/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/voltagent-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L235)

**Visual reference · 视觉参考**　An electric-green accent on near-black surfaces and editor mockups support concentrated log reading.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　深色日志用亮绿定位当前事件，查看旧失败时暂停跟随并提示新增数量。

**Same action · 同一步操作**　`Pause and inspect` → `3 newer events`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Pinned event
09:12:44
Following
Paused
Waiting
3 events
Failures only
Importer · All levels
09:12:43   auth     ok
09:12:44   fetch    failed
09:12:45   retry    ok
09:12:44 · fetch failed · timeout
3 newer events · Resume
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/voltagent/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/voltagent-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L358)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　An on-call engineer needs to read one timeout while the event stream continues.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#voltagent`

Reset before each trial. Keep the steps within a trial together. Open **Trace context** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Trace context**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　暂停定位超时，只看失败，取消筛选再恢复跟随。

`Pause and inspect` → `Failures only` → `All events` → `3 newer events · Resume`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L203)

**Separate trial · 重置后另试**

**UX.md**　`Failures only` → `1 timeout`　·　Undo / 返回　`All events`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
All events
1 timeout · fetch
09:12:44   fetch    failed
Live
Pause and inspect
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Live updates · 实时变化](https://github.com/Billy775326/frontend-md/blob/main/patterns/feedback/live.md)　Offer resume at the green event marker, with the unread count beside it. During incident export, freeze the selected interval even after following resumes.

在事件处恢复跟随，导出时锁定选中区间。

Reserve green for the selected trace cursor. Pair each event with an explicit outcome and pause following the live tail during inspection.

**Trade-off · 取舍**　Coloring every successful event green overwhelms the current selection.

**Check in your project · 项目验收**　Pause on an older failure and append new events. Selection stays fixed and a count offers a way back to live output.

**Study prompt · 用户验证**　For a job console preserve stream offsets. Ask whether the feed stopped or only the viewport froze and count lost events.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← v0](https://github.com/Billy775326/frontend-md/wiki/Example-v0) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-voltagent) · [xAI →](https://github.com/Billy775326/frontend-md/wiki/Example-x-ai)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/voltagent.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L181) · [10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work)

[↑ Compare · 返回对照图](#user-content-example-voltagent)
