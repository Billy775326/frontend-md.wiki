[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) / [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai)

# Cohere · 检索实验对比

**Compare retrieval experiments**

Two local implementations, one visual reference and the same fictional data. 两版均由本项目实现，数据为虚构样例。点击图片查看原图。

[Visual source · 视觉来源](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/cohere/DESIGN.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L37) · [Interaction · 交互代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/ai.js#L34)

## DESIGN.md

**Visual reference · 视觉参考**　Mineral cards and deep green bands divide the white editorial field. A research table supplies a denser comparison surface.

The main task comes first. **Evaluation setup** follows below. 主任务在上，相关资料在页面下方。

[![Cohere · DESIGN.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design.png)

## DESIGN.md + UX.md

Filter rows while keeping Evaluation setup nearby. Clear an unmatched query to restore the table. 在表格中筛选记录，同时核对 Evaluation setup。无匹配时可清除条件，恢复原列表。

[![Cohere · DESIGN.md + UX.md](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design-ux.png)](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/cohere-design-ux.png)

## Try both pages · 动手对照

[Try it offline](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线体验](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#cohere`

`Support tickets` → `Run B unavailable`

Open **Evaluation setup** and press Esc to return. In the UX version, inspect **Metric** alongside your work. Try **Focus** to hide the panel.

打开 **Evaluation setup**，按 Esc 返回。切到第二版，可在工作区旁核对 **Metric**，再点 **Focus** 收起资料区。

## Review · 设计评审

Use one band to identify the dataset, then align model scores underneath. Select two runs to inspect mismatched results.

深绿分区标明数据集，表格按同一尺度对齐分数，切换数据集后清除失效对比。

**Trade-off · 取舍**　Cards with independent scales can make small improvements look large.

**Check in your project · 项目验收**　Change the dataset while comparing two runs. Incompatible scores disappear and the new dataset is named.

The example demonstrates one interaction. Usability requires separate testing. 以上是设计提案，尚未通过真实用户测试验证效果。

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/ai/cohere.md) · [06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables)

---

[← Claude](https://github.com/Billy775326/frontend-md/wiki/Example-claude) · [AI & LLM Platforms · AI 与大模型平台](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai) · [DeepSeek →](https://github.com/Billy775326/frontend-md/wiki/Example-deepseek)
