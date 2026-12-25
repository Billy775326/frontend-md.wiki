**Ollama · 本地安装验证**

**Verify a local installation**　Separate the package action from checking the installed version. Compare the returned string with the expected version before showing a match. 安装与验版本分开，比较示例返回值后才显示匹配，切换系统要重新检查。

[AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　你在 Linux 电脑上拿到了安装包。凭页面现在的内容能否断定已经安装成功？

<a name="example-ollama"></a>

**Same action · 同一步操作**　`Linux` → `Linux package`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png" width="49%" align="top" alt="Ollama · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png" width="49%" align="top" alt="Ollama · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png" width="100%" align="top" alt="Ollama · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png" width="100%" align="top" alt="Ollama · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-ollama)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Install locally**
>
> Set up the desktop runtime and check which build is installed.

**Base example · 基础示例**　`Linux` → `Linux package`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
macOS
Linux
Linux package
sudo apt install ./sample-linux.deb
Step 2 · Verify separately
sample --version
Expected: 1.2.0
Illustrative package names only
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ollama/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ollama-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L135)

**Visual reference · 视觉参考**　A sparse white page centers a black pill and terminal snippet with almost no decoration.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　极简安装页将平台选择、复制命令和验证输出连在一起，区分已复制与已安装。

**Same action · 同一步操作**　`Linux` → `Linux package`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Linux package
Install locally
Verify separately
macOS
Linux
Linux package
sudo apt install ./sample-linux.deb
Step 2 · Verify separately
sample --version
Expected: 1.2.0
Illustrative package names only
Check sample output
Unchecked · Simulation only
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/ollama/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ollama-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L216)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A new Linux user needs to distinguish obtaining a package from verifying the installed version.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ollama`

Reset before each trial. Keep the steps within a trial together. Open **Installation notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Installation notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先看示例输出，切换到 Linux，核对软件包和验证命令，再回到 macOS。

`Check sample output` → `Linux` → `Check sample output` → `Clear check` → `macOS`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/ai.js#L117)

**Separate trial · 重置后另试**

**UX.md**　`Check sample output` → `Version matches`　·　Undo / 返回　`Clear check`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
macOS
Linux
macOS package
open sample-mac.pkg
Step 2 · Verify separately
sample --version
Expected: 1.2.0
Illustrative package names only
Clear check
Version matches · 1.2.0
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Scoped input · 输入归属](https://github.com/Billy775326/frontend-md/blob/main/patterns/forms/draft.md)　Put copy under the selected platform and verify in the next terminal step. For managed machines, show the administrator route before offering a local command.

复制后另行验证。受管设备先说明管理员安装路径。

Place a platform selector above a copyable command and expected output. Keep installation and verification as distinct steps.

**Trade-off · 取舍**　A download-only hero leaves developers guessing whether the runtime works.

**Check in your project · 项目验收**　Change platform after copying. The visible command and clipboard action agree, and verification remains separately labeled.

**Study prompt · 用户验证**　For a desktop update substitute the build ID. Ask what has actually run on this machine and note any false installation claim.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Mistral AI](https://github.com/Billy775326/frontend-md/wiki/Example-mistral-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#user-content-example-ollama) · [OpenAI →](https://github.com/Billy775326/frontend-md/wiki/Example-openai)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/ollama.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L117) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

[↑ Compare · 返回对照图](#user-content-example-ollama)
