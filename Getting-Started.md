**Getting started** explains how to run the examples offline, compare the two designs and adapt a workflow to a project.

[Home](https://github.com/Billy775326/frontend-md/wiki) · [简体中文](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN) · [Use in a project](#user-content-project)

## Try your first example

[Download the project ZIP](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) and extract it. Open the HTML files below in a browser. Examples run locally with sample data. You can follow the screenshots here without installing anything.

The [workflow index](https://github.com/Billy775326/frontend-md/wiki/Gallery-Index) includes business tools. For [bulk leave review](https://github.com/Billy775326/frontend-md/wiki/Enterprise-days), open `enterprise/index.html`, search “bulk leave”, select Ivy and compare both modes. Try **Keep pending only**.

### 1. One draft, two page layouts

Open `examples/gallery/index.html` and search for **Slack**. Select **DESIGN.md**, replace the draft under **Launch plan** with `Check the date`, then switch to **DESIGN.md + UX.md**. Select **Full page**.

<a name="example-slack"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Select a thumbnail to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png" width="49%" align="top" alt="Slack · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png" width="49%" align="top" alt="Slack · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design.png" width="100%" align="top" alt="Slack · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/slack-design-ux.png" width="100%" align="top" alt="Slack · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails](#user-content-example-slack)

</details>

**Check** — The first page stacks the discussion and reply. The second places the conversation alongside the channel context on wide screens. **Sprint notes** should show `Prototype reviewed`. Return to **Launch plan** and verify that your edit survives. Select **Preview channel share**, then switch threads. Verify the preview closes before another message can be shared. [See the walkthrough](https://github.com/Billy775326/frontend-md/wiki/Example-slack)

### 2. Recover a failed save

Open `examples/queue/index.html`. Choose **Linear · Review**, search for **Mobile** and select **Mobile support answers**. Note the task ID **#3**. Enable **Simulate one failed save**, rename the task and save it twice, waiting for the first error before retrying.

**Check** — The failure keeps the edited name. After retrying, the list and detail agree and the ID is still **#3**. Reloading resets the example. [Follow the screenshots through removal and recovery](https://github.com/Billy775326/frontend-md/wiki/UX).

### 3. Check what a reader understood

In the gallery select **5 highlights**, then [Anthropic](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic). Ask whether the study supports a claim about phone readers. Try both versions with a reset between attempts. Find the restriction in the third citation. Try the second citation, retry the failed lookup and press Escape. Check which sentence has focus. The sample covers desktop reading only. A successful click alone cannot tell you if a reader caught that distinction.

### 4. Compare incompatible scores

In [Cohere](https://github.com/Billy775326/frontend-md/wiki/Example-cohere), try **Compare recall** before changing the dataset. On **Support tickets** only one run is available. Returning to **Product manuals** restores the comparison. Check whether you can explain why the result disappeared. Each of the 134 walkthroughs includes a question you can put to a participant.

[Workspace navigation](https://github.com/Billy775326/frontend-md/wiki/Workspace-navigation) shows how to keep a note and a filter while collapsing the sidebar. Read **Control choice and limits** under Review on any case page before reusing its controls.

<a name="project"></a>

## Use in a project

Start with one workflow. Keep your existing project instructions and merge only the rules that apply.

| File | Decision to record |
| --- | --- |
| [DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/DESIGN.md) | Which layout, typography, colors and controls already belong to this product? The link shows the monitoring example. |
| [UX.md](https://github.com/Billy775326/frontend-md/blob/main/UX.md) | What happens to input, focus and selection on success, cancellation and failure? |
| [docs/ui.md](https://github.com/Billy775326/frontend-md/blob/main/docs/ui.md) | Which object does each action affect and where does it live on this page? Start with the [worksheet](https://github.com/Billy775326/frontend-md/blob/main/templates/ui.md). |
| [AGENTS.md](https://github.com/Billy775326/frontend-md/blob/main/templates/AGENTS.md) | Which files should the coding agent read and what evidence should it return? |

For a task list, put creation above the collection. Make the name open the record. Offer rename and removal in detail when those actions are infrequent. Check them against the [CRUD appendix](https://github.com/Billy775326/frontend-md/blob/main/UX.md#appendix--crud-coverage-review).

### A request you can adapt

> Read DESIGN.md, UX.md and docs/ui.md. Let an operator filter the task list, open the second match and rename it. Simulate one failed save and retry. Keep the draft, query and record ID. Use the keyboard and a narrow screen. Report the final name, ID and focus position, along with any untested behavior.

For a real service, verify permission checks and ambiguous write outcomes separately. The local example simulates a known failure before the write.

[Compare layouts →](https://github.com/Billy775326/frontend-md/wiki/UI) · [Browse categories](https://github.com/Billy775326/frontend-md/wiki/Gallery#user-content-categories)
