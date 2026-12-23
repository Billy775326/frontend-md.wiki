**Layout comparison** shows how a table and a detail panel support different decisions about the same monitoring tasks.

[Home](https://github.com/Billy775326/frontend-md/wiki) · [简体中文](https://github.com/Billy775326/frontend-md/wiki/UI-zh-CN) · [Next · UX walkthrough](https://github.com/Billy775326/frontend-md/wiki/UX) · [Gallery](https://github.com/Billy775326/frontend-md/wiki/Gallery)

Open [the monitoring example](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) and search for **Mobile**. Two tasks match. One has completed 4 of 12 samples, the other 8 of 8. Which layout makes the next decision easier?

## Compare the runs

The [IBM-inspired table](https://github.com/Billy775326/frontend-md/blob/main/profiles/media/ibm.md) lines up model, status, sample counts and time. The task name opens detail. A second entry link would repeat that destination. Creation belongs above the collection. Rename and removal belong to a single task in this flow.

<details>
<summary>Select the thumbnail to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/compare.png" width="65%" alt="Comparison table with Mobile search visibility at 4 of 12 and Mobile support answers at 8 of 8"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/compare.png" width="100%" alt="Comparison table with Mobile search visibility at 4 of 12 and Mobile support answers at 8 of 8"></picture>

[Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/compare.png)

</details>

**Try it** — Find the running batch without opening a row. Open it to see why editing is unavailable. Press Escape and check that focus returns to the task name.

## Review successive plans

Switch to **Linear · Review**. Select **Mobile support answers**. In the [split layout](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/linear.app.md), the list stays in place while the inspector identifies task #3, its plan and available actions.

<details>
<summary>Select the thumbnail to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/review.png" width="65%" alt="Task 3 selected beside its North and Atlas plan and eight completed answers"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/review.png" width="100%" alt="Task 3 selected beside its North and Atlas plan and eight completed answers"></picture>

[Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/review.png)

</details>

**Try it** — Switch between the two names. The selected row, heading, ID and actions should change together. For repeated status edits, compare the [inline alternative](https://github.com/Billy775326/frontend-md/blob/main/profiles/productivity/monday.md).

## Make room on a phone

At 760 CSS pixels or less, the review layout opens the selected task in a dialog. The comparison layout stacks fields with labels. The same record is shown below at 390 pixels.

<details>
<summary>Select the thumbnail to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/phone.png" width="180" alt="Mobile task dialog showing task 3 and a visible keyboard focus outline on Close"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/phone.png" width="390" alt="Mobile task dialog showing task 3 and a visible keyboard focus outline on Close"></picture>

[Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/phone.png)

</details>

**Try it** — Open detail with Enter and press Escape. The filter and invoking task remain available. Inspect both sides of the breakpoint at 760 and 761 pixels.

[UI workflow](https://github.com/Billy775326/frontend-md/blob/main/docs/ui.md) · [Visual tokens](https://github.com/Billy775326/frontend-md/blob/main/DESIGN.md) · [Run the example](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [Follow task #3 through a failed save](https://github.com/Billy775326/frontend-md/wiki/UX)
