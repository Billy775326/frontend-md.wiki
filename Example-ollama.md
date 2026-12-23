[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Ollama · 本地安装验证

**Verify a local installation**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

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

[DESIGN.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ollama-design.png) · [DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/ollama/DESIGN.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L166)

[![Ollama · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design.png)

**Visual reference · 视觉参考**　A sparse white page centers a black pill and terminal snippet with almost no decoration.

## DESIGN.md + UX.md

Separate the package action from checking the installed version. Compare the returned string with the expected version before showing a match. 安装与验版本分开，比较示例返回值后才显示匹配，切换系统要重新检查。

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

[DESIGN.md + UX.md · Full image / 整页截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/ollama-design-ux.png) · [UX.md · 专属规范](https://github.com/Billy775326/frontend-md/blob/main/ux/ai/ollama/UX.md) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/ai.js#L255)

[![Ollama · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/ollama-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#ollama`

Choose a version and reset before each action. Open **Installation notes** and press Esc to verify the result is retained.

每次切换版本后先点 **Reset**，再按对应步骤操作。打开 **Installation notes**，按 Esc 返回，核对操作结果是否保留。

## Review · 设计评审

Place a platform selector above a copyable command and expected output. Keep installation and verification as distinct steps.

极简安装页将平台选择、复制命令和验证输出连在一起，区分已复制与已安装。

**Trade-off · 取舍**　A download-only hero leaves developers guessing whether the runtime works.

**Check in your project · 项目验收**　Change platform after copying. The visible command and clipboard action agree, and verification remains separately labeled.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/ollama.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L117) · [08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states)

---

[← Mistral AI](https://github.com/Billy775326/frontend-md/wiki/Example-mistral-ai) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [OpenAI →](https://github.com/Billy775326/frontend-md/wiki/Example-openai)
