**Save and recovery** follows a draft through a failed save, a retry and restoration from the trash.

[Home](https://github.com/Billy775326/frontend-md/wiki) · [简体中文](https://github.com/Billy775326/frontend-md/wiki/UX-zh-CN) · [UI layouts](https://github.com/Billy775326/frontend-md/wiki/UI) · [Gallery](https://github.com/Billy775326/frontend-md/wiki/Gallery)

Use the [offline example](https://github.com/Billy775326/frontend-md/wiki/Getting-Started). Choose **Linear · Review**, search for **Mobile** and select **Mobile support answers**. Remember its ID, **#3**. Leave the page open throughout. Reloading resets the sample data.

## 1. Preserve the draft

Check **Simulate one failed save** in the footer. Choose **Rename**, type `Mobile support review` and press **Save**. The example simulates a confirmed failure before a write. It keeps the editor open, explains what to do and returns focus to the field.

<details>
<summary>Select the thumbnail to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/retry.png" width="65%" alt="Failed save with the edited title intact and the error next to the field"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/retry.png" width="100%" alt="Failed save with the edited title intact and the error next to the field"></picture>

[Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/retry.png)

</details>

**Check the boundary** — Press Escape and cancel the discard confirmation. The editor should still contain your draft. An unchanged form can close without this prompt.

## 2. Retry without duplicating the task

Save again. Look for the same ID in the confirmation and inspector. The name changes in both the list and detail. Both filtered matches remain visible, and keyboard focus returns to the renamed task.

<details>
<summary>Select the thumbnail to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/saved.png" width="65%" alt="Confirmation and selected record both identify task 3 with the new name"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/saved.png" width="100%" alt="Confirmation and selected record both identify task 3 with the new name"></picture>

[Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/saved.png)

</details>

**Try a variation** — Rename it to `Support review` so the current filter excludes it. Use the offered action to clear the search and find the saved task. The saved record must keep ID #3.

## 3. Review the consequence

Choose **Move to trash** for the renamed task. Read its name and the recovery limit. Cancel once, check the item is unchanged, then repeat and confirm.

<details>
<summary>Select the thumbnail to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/confirm.png" width="65%" alt="Confirmation names the task and says it can be restored until reload"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/confirm.png" width="100%" alt="Confirmation names the task and says it can be restored until reload"></picture>

[Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/confirm.png)

</details>

## 4. Restore the original record

Open **Trash** and inspect the task. Choose **Restore** and **Back to tasks**. Look for the edited title and ID #3 in the original list. Switching collections clears the search.

<details>
<summary>Select the thumbnail to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/trash.png" width="65%" alt="Trash shows the renamed task with a Restore action in its inspector"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/trash.png" width="100%" alt="Trash shows the renamed task with a Restore action in its inspector"></picture>

[Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/trash.png)

</details>

## What to verify in a product

| UX.md section | Observable result |
| --- | --- |
| 05 · Forms and drafts | A confirmed failure preserves input and makes the next step clear. |
| 07 · Dialogs | Escape backs out one decision at a time. Focus remains useful. |
| 09 · Recovery | Retrying a confirmed failure changes the same record. An unknown server outcome needs a separate check before retrying. |
| 11 · State retention | Filters survive editing. Restoring preserves identity. |
| 16 · Acceptance | Check the record, count and focus as well as the notification. |

This example uses in-memory data. It does not exercise concurrency or a remote service. For more on switching records with unsaved edits, read the [draft test example](https://github.com/Billy775326/frontend-md/blob/main/README.md#turn-a-design-choice-into-a-test).

[UX.md](https://github.com/Billy775326/frontend-md/blob/main/UX.md) · [Browser cases](https://github.com/Billy775326/frontend-md/blob/main/tests/queue.mjs) · [Screenshot checks](https://github.com/Billy775326/frontend-md/blob/main/tests/previews.mjs)
