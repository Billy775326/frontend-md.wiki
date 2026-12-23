[Categories · 分类](https://github.com/Billy775326/frontend-md/wiki/Gallery) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/UX.md) · [中文规范](https://github.com/Billy775326/frontend-md/blob/main/docs/UX.zh-CN.md)

# Find an example by question · 按交互问题找示例

Pick a question, then choose a case to see the proposed change. Numbers follow UX.md. 选择问题后，点击案例名称查看前后对照。编号对应 UX.md。

<a name="questions"></a>

- [01 · What needs to be visible together? · 哪些信息需要放在一起？](#rule-01)
- [02 · How do I get back to the right place? · 如何回到原来的位置？](#rule-02)
- [03 · Which control fits this task? · 这个动作适合什么控件？](#rule-03)
- [04 · What will this action affect? · 这次操作会影响谁或什么？](#rule-04)
- [05 · What does the user need to enter? · 用户需要填写或选择什么？](#rule-05)
- [06 · Which values should line up? · 哪些数据需要对齐比较？](#rule-06)
- [07 · Where should focus go when I close a dialog? · 关闭弹窗后焦点去哪？](#rule-07)
- [08 · How do I know what happened? · 怎么确认操作结果？](#rule-08)
- [09 · When is it safe to retry? · 失败后何时可以重试？](#rule-09)
- [10 · What can I do while data changes? · 数据更新时还能做什么？](#rule-10)
- [11 · What should survive a change of view? · 切换视图要保留什么？](#rule-11)
- [12 · What moves on a small screen? · 窄屏怎么重排？](#rule-12)
- [13 · How do I avoid ambiguous local times? · 怎样避免时区误解？](#rule-13)
- [14 · Can I use this without hover or color cues? · 不靠悬停或颜色能否操作？](#rule-14)
- [15 · What can wait until later? · 哪些信息可以稍后展示？](#rule-15)
- [16 · How can I verify the outcome? · 如何验收操作结果？](#rule-16)

<a name="rule-01"></a>

## What needs to be visible together? · 哪些信息需要放在一起？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Hugging Face](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-huggingface) | Same short name, no owner · 同名模型未显示归属 |
| [Expo](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-expo) | No build or platform identity · 安装入口缺少平台和版本 |
| [Threads](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-threads) | Replies lack their parent · 回复被平铺，缺少父帖关系 |
| [Palantir](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise#case-palantir) | Equal counters hide the exception · 平铺数值没有指出异常对象 |

[01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture) · [↑ Questions · 问题目录](#questions)

<a name="rule-02"></a>

## How do I get back to the right place? · 如何回到原来的位置？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Anthropic](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-anthropic) | Evidence detached from the claim · 引用与结论分离 |
| [OpenAI](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-openai) | Images replace dates and types · 大图缺少日期与类型 |
| [Perplexity](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-perplexity) | References lack claim anchors · 文末来源没有主张锚点 |
| [xAI](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-x-ai) | Release pages have no comparison path · 版本介绍缺少切换入口 |
| [GitHub](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-github) | Separate threads hide the target · 分散讨论无法直达回复 |
| [Jenkins](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-jenkins) | Latest output hides the first error · 日志末尾无法定位首个错误 |
| [Raycast](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-raycast) | Commands sit behind nested menus · 高频命令藏在多级菜单 |
| [Databricks](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-databricks) | Lineage has no path back · 血缘关系没有返回路径 |
| [Prisma](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-prisma) | Relations hide traversal history · 关联视图不保留上级对象 |
| [Arc](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-arc) | Deadlines hidden in a carousel · 迁移期限藏在轮播中 |
| [GitBook](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-gitbook) | Version change loses the topic · 切换版本后丢失章节 |
| [Ferrari](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#case-ferrari) | No direct access to a season · 连续放映缺少年份入口 |

[02. Navigation](https://github.com/Billy775326/frontend-md/blob/main/UX.md#02-navigation) · [↑ Questions · 问题目录](#questions)

<a name="rule-03"></a>

## Which control fits this task? · 这个动作适合什么控件？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [ElevenLabs](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-elevenlabs) | Two players compete · 两路音频同时播放 |
| [Nuxt](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-nuxt) | Compatibility is invisible · 列表看不到版本兼容性 |
| [Docker](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-docker) | Command ignores platform · 复制命令没有目标架构 |
| [monday.com](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-monday) | A routine update opens a full form · 高频状态更新需要打开整张表单 |
| [HP](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-hp) | Different models share one list · 下载清单未区分机型 |
| [Suno](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-suno) | Independent players obscure the playhead · 各版本进度相互独立 |
| [Uber](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-uber) | A map pin hides the entrance · 地图定位看不出具体入口 |
| [BMW M](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#case-bmw-m) | Video has no sector markers · 视频缺少分段定位 |

[03. Control selection](https://github.com/Billy775326/frontend-md/blob/main/UX.md#03-control-selection) · [↑ Questions · 问题目录](#questions)

<a name="rule-04"></a>

## What will this action affect? · 这次操作会影响谁或什么？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Claude](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-claude) | Repeated decisions interrupt reading · 段段都要处理操作 |
| [OpenCode AI](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-opencode-ai) | Copy includes output and prompt · 复制范围包含提示符和输出 |
| [Bitbucket](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-bitbucket) | Approval scope is ambiguous · 逐文件审批却没有修订范围 |
| [Cursor](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-cursor) | All edits share one decision · 两处修改只能一起采纳 |
| [GitLab](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-gitlab) | Retry scope is hidden · 重试看不出受影响阶段 |
| [Superhuman](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-superhuman) | Toolbars compete with subject lines · 操作条挤占邮件主题空间 |
| [Vercel](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-vercel) | Actions lack an environment · 预览与上线目标混淆 |
| [Warp](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-warp) | History runs immediately · 历史命令未检查目录就执行 |
| [Composio](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-composio) | No account or scope review · 授权前看不到账号与范围 |
| [HashiCorp](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-hashicorp) | Counts conceal affected resources · 总数掩盖移除对象 |
| [PlanetScale](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-planetscale) | No direction for a schema change · 缺少源分支和目标分支 |
| [Supabase](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-supabase) | One save for the entire grid · 整表保存可能误改其他行 |
| [Intercom](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-intercom) | Handoff hides what gets shared · 转接前看不到共享范围 |
| [SAP](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-sap) | Approval precedes context · 未见金额和权限就能点审批 |
| [Slack](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-slack) | Reply destination is ambiguous · 回复框未标明接收范围 |
| [Clay](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#case-clay) | Conflicting data gets overwritten · 冲突字段只能批量覆盖 |
| [Sketch](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#case-sketch) | Reset affects all overrides · 重置文案也会清掉其他覆盖值 |
| [Chase](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-chase) | Repeated calls obscure conditions · 申请按钮掩盖适用条件 |
| [PayPal](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-paypal) | Equal amounts lack identity · 相同金额缺少请求方 |
| [Ramp](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-ramp) | One uploader for unrelated expenses · 上传区域无法区分费用归属 |
| [Wise](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-wise) | Rate alone hides the amount received · 只显示汇率看不到实收金额 |
| [Ghost](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-ghost) | Test and full delivery look alike · 测试和正式发送入口容易混淆 |
| [IBM](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-ibm) | Duplicate links and competing row actions · 入口重复，低频操作挤占信息列 |
| [Renault](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#case-renault) | Option replacement has no warning · 套件替换没有冲突提示 |

[04. Actions and consequences](https://github.com/Billy775326/frontend-md/blob/main/UX.md#04-actions-and-consequences) · [↑ Questions · 问题目录](#questions)

<a name="rule-05"></a>

## What does the user need to enter? · 用户需要填写或选择什么？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [DeepSeek](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-deepseek) | Shortcuts push the prompt down · 入口过多挤压提问区 |
| [Kraken](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-kraken) | Threshold direction is missing · 阈值缺少触发方向 |
| [Nike](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#case-nike) | Stock ignores size and finish · 库存未关联配色和尺码 |

[05. Forms and drafts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#05-forms-and-drafts) · [↑ Questions · 问题目录](#questions)

<a name="rule-06"></a>

## Which values should line up? · 哪些数据需要对齐比较？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Cohere](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-cohere) | The dataset is missing · 分数缺少数据集范围 |
| [LangChain](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-langchain) | Identical calls lack trace IDs · 同名调用缺少标识 |
| [Minimax](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-minimax) | Each slide hides the other limit · 轮播需要记住上一项限制 |
| [Vite](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-vite) | Total hides the slow stage · 总时长无法说明慢在哪一步 |
| [Algolia](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-algolia) | A single ranking hides movement · 单一排序看不到排名变化 |
| [ClickHouse](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-clickhouse) | Metric values lose their keys · 数值与查询标识分离 |
| [MongoDB](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-mongodb) | Nested values are flattened · 展开后数组下标丢失 |
| [Oracle](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-oracle) | Values are split across tabs · 不同单据需要来回切换 |
| [Sentry](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-sentry) | Event count hides user impact · 事件数无法代表受影响人数 |
| [Snowflake](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-snowflake) | Usage total hides the spike · 汇总用量掩盖短期峰值 |
| [Linear](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-linear-app) | Reading requires reopening detail · 逐条打开详情打断连续审阅 |
| [Miro](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#case-miro) | Voting list loses board positions · 投票列表缺少白板位置 |
| [Mercury](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-mercury) | Extracted text has no source beside it · 识别字段无法就近核对原件 |
| [NerdWallet](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-nerdwallet) | Different periods share one comparison · 费用比较缺少统一周期 |
| [Airbnb](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#case-airbnb) | A map hides trip totals · 地图缺少入住范围与总价 |
| [Meta](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#case-meta) | No generation compatibility · 展示设备却未注明适配代际 |
| [DJI](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-dji) | Photos omit capture settings · 样片缺少设备和拍摄参数 |
| [NVIDIA](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-nvidia) | No setup behind a result · 结果未注明测试配置 |
| [PlayStation](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-playstation) | Editions lack a feature comparison · 不同版本缺少内容对照 |
| [McKinsey](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise#case-mckinsey) | Chart omits sample and period · 图表缺少样本与时间范围 |
| [BMW](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#case-bmw) | Trim data sits on separate pages · 配置需要跨页记忆 |
| [Lamborghini](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#case-lamborghini) | Changing perspective obscures the finish · 比较涂装时视角不一致 |

[06. Lists and tables](https://github.com/Billy775326/frontend-md/blob/main/UX.md#06-lists-and-tables) · [↑ Questions · 问题目录](#questions)

<a name="rule-07"></a>

## Where should focus go when I close a dialog? · 关闭弹窗后焦点去哪？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Queue](https://github.com/Billy775326/frontend-md/wiki/UI) · [监测任务](https://github.com/Billy775326/frontend-md/wiki/UI-zh-CN) | Return focus after Escape · 退出后焦点归位 |

[07. Dialogs, drawers and pages](https://github.com/Billy775326/frontend-md/blob/main/UX.md#07-dialogs-drawers-and-pages) · [↑ Questions · 问题目录](#questions)

<a name="rule-08"></a>

## How do I know what happened? · 怎么确认操作结果？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Gemini](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-gemini) | Files are hidden away from the question · 附件失败原因藏在侧栏 |
| [Ollama](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-ollama) | Download has no verification step · 下载后没有验证步骤 |
| [Together AI](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-together-ai) | Estimate has no workload context · 吞吐量缺少负载假设 |
| [Replit](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-replit) | Workspace and run share one status · 工作区就绪掩盖运行失败 |
| [Retool](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-retool) | Field binding lacks a preview · 配置字段时看不到结果 |
| [CircleCI](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-circleci) | Only the last result survives · 只显示重试后的结果 |
| [Mixpanel](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-mixpanel) | Percentage without population · 百分比缺少人数与口径 |
| [Sanity](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-sanity) | Preview has no revision label · 预览未标注修订版本 |
| [Basecamp](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-basecamp) | The unanswered date is unclear · 汇报总数无法定位未答日期 |
| [Webflow](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#case-webflow) | No explanation for a blocked action · 发布受阻却没有修正提示 |
| [Coinbase](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-coinbase) | Pending and settled are combined · 待入账金额混入余额 |
| [Square](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-squareup) | Preview omits quantities · 收据预览缺少数量 |
| [mydealz](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#case-mydealz) | Popularity looks like availability · 热度无法说明优惠是否有效 |
| [Shopify](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#case-shopify) | Preview and live theme look alike · 试装与线上主题缺少区分 |
| [Oura](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-oura) | Missing readings look continuous · 连续图形隐藏缺测日期 |
| [SpaceX](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-spacex) | Status depends on video playback · 时间依赖视频播放 |
| [Vodafone](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-vodafone) | Units and renewal periods are mixed · 不同单位被合并成一个百分比 |

[08. Feedback and states](https://github.com/Billy775326/frontend-md/blob/main/UX.md#08-feedback-and-states) · [↑ Questions · 问题目录](#questions)

<a name="rule-09"></a>

## When is it safe to retry? · 失败后何时可以重试？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [v0](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-v0) | Failed generation replaces the preview · 生成失败覆盖旧预览 |
| [Resend](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-resend) | Resend includes delivered mail · 失败重发包含成功收件人 |
| [Stripe](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-stripe) | Event retry includes healthy endpoints · 重试整个事件会重复投递 |

[09. Errors and recovery](https://github.com/Billy775326/frontend-md/blob/main/UX.md#09-errors-and-recovery) · [↑ Questions · 问题目录](#questions)

<a name="rule-10"></a>

## What can I do while data changes? · 数据更新时还能做什么？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [VoltAgent](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-voltagent) | Live updates displace the failure · 实时滚动挤走错误行 |
| [Zapier](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-zapier) | No way to test a single step · 运行全部无法隔离单步影响 |
| [Binance](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-binance) | Price has no freshness indicator · 行情没有更新时间 |
| [1win](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-1win) | Rotating scores hide the pinned game · 轮播切走正在看的比赛 |
| [Al Jazeera](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-aljazeera) | Updates displace the reading position · 新消息挤走正在阅读的段落 |

[10. Asynchronous work](https://github.com/Billy775326/frontend-md/blob/main/UX.md#10-asynchronous-work) · [↑ Questions · 问题目录](#questions)

<a name="rule-11"></a>

## What should survive a change of view? · 切换视图要保留什么？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Midjourney](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-midjourney) | The candidate replaces the reference · 切换候选后参考图消失 |
| [Replicate](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-replicate) | Live edits obscure saved inputs · 当前输入与生成参数混在一起 |
| [Storybook](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-storybook) | Thumbnails lose state and width · 缩略图缺少具体变体和宽度 |
| [Svelte](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-svelte) | One reset for all exercises · 全局重置影响无关练习 |
| [Netlify](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-netlify) | Preview tracks the newest build · 预览被新构建替换 |
| [PostHog](https://github.com/Billy775326/frontend-md/wiki/Gallery-infrastructure#case-posthog) | An event opens outside playback · 查看事件脱离回放位置 |
| [Loom](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-loom) | Comment has no playback anchor · 评论缺少播放时间锚点 |
| [Mintlify](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-mintlify) | Playground loses custom parameters · 切换示例丢失自定义参数 |
| [Airtable](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#case-airtable) | View copies hide record identity · 各视图副本缺少统一记录标识 |
| [Figma](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#case-figma) | Detached comments have no anchor · 评论没有关联画布元素 |
| [Saint Laurent](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#case-ysl) | Detail view loses the selected size · 细节页不保留尺码 |
| [Starbucks](https://github.com/Billy775326/frontend-md/wiki/Gallery-commerce#case-starbucks) | Store choice hides substitutions · 更换门店时看不到已选配料 |
| [Apple](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-apple) | The gallery hides configuration · 大图遮蔽已选配置 |
| [Spotify](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-spotify) | Current track mixed with upcoming items · 播放中的曲目混在待播列表里 |
| [WIRED](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-wired) | Figure opens away from the paragraph · 图表与引用段落分开 |
| [Deloitte](https://github.com/Billy775326/frontend-md/wiki/Gallery-enterprise#case-deloitte) | Inquiry repeats earlier choices · 咨询表要求重填筛选条件 |
| [Tesla](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#case-tesla) | Corrections require restarting · 修改配置需要重新开始 |

[11. State retention](https://github.com/Billy775326/frontend-md/blob/main/UX.md#11-state-retention) · [↑ Questions · 问题目录](#questions)

<a name="rule-12"></a>

## What moves on a small screen? · 窄屏怎么重排？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Runway](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-runwayml) | Tools displace the shot · 工具栏占据取景空间 |
| [Tailwind CSS](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-tailwindcss) | Static classes hide breakpoints · 静态类名看不出生效条件 |
| [Framer](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#case-framer) | Only device presets are available · 只能选择预设设备 |

[12. Responsive layouts](https://github.com/Billy775326/frontend-md/blob/main/UX.md#12-responsive-layouts) · [↑ Questions · 问题目录](#questions)

<a name="rule-13"></a>

## How do I avoid ambiguous local times? · 怎样避免时区误解？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Cal.com](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-cal) | Time without date or zone · 预约时刻缺少日期和时区 |

[13. Localization](https://github.com/Billy775326/frontend-md/blob/main/UX.md#13-localization) · [↑ Questions · 问题目录](#questions)

<a name="rule-14"></a>

## Can I use this without hover or color cues? · 不靠悬停或颜色能否操作？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Gamma](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-gamma) | Thumbnails lack section boundaries · 缩略图没有章节归属 |
| [Revolut](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-revolut) | Color alone distinguishes accounts · 账户仅靠颜色区分 |
| [Pinterest](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-pinterest) | Hover is the only save path · 收藏只能依靠悬停 |
| [Dell (1996)](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro#case-dell-1996) | Image-only categories · 仅靠图片识别分类 |
| [Nintendo.com (2001)](https://github.com/Billy775326/frontend-md/wiki/Gallery-retro#case-nintendo-2001) | Navigation depends on hover · 导航只能悬停触发 |

[14. Accessibility](https://github.com/Billy775326/frontend-md/blob/main/UX.md#14-accessibility) · [↑ Questions · 问题目录](#questions)

<a name="rule-15"></a>

## What can wait until later? · 哪些信息可以稍后展示？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Character.AI](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-character) | Registration blocks the sample · 注册遮住试聊内容 |
| [Jobright](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-jobright) | Scores hide the reason · 只有分数看不出匹配原因 |
| [Mistral AI](https://github.com/Billy775326/frontend-md/wiki/Gallery-ai#case-mistral-ai) | Requirements appear after selection · 选择前看不到部署条件 |
| [Lovable](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#case-lovable) | Setup precedes the brief · 先配环境再写需求 |
| [Notion](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-notion) | Every block carries a toolbar · 每个段落都重复工具栏 |
| [Todoist](https://github.com/Billy775326/frontend-md/wiki/Gallery-productivity#case-todoist) | Metadata blocks quick capture · 填写附加信息打断记录 |
| [Dribbble](https://github.com/Billy775326/frontend-md/wiki/Gallery-creative#case-dribbble) | Contact actions overwhelm the work · 联系表单挤占作品空间 |
| [Mastercard](https://github.com/Billy775326/frontend-md/wiki/Gallery-finance#case-mastercard) | Eligibility is hidden behind imagery · 权益页面缺少地区条件 |
| [The Verge](https://github.com/Billy775326/frontend-md/wiki/Gallery-media#case-theverge) | Every story competes for the lead · 所有资讯都使用头条层级 |
| [Bugatti](https://github.com/Billy775326/frontend-md/wiki/Gallery-automotive#case-bugatti) | Labels compete with the finish · 常驻说明抢占外观视野 |

[15. Cognitive load](https://github.com/Billy775326/frontend-md/blob/main/UX.md#15-cognitive-load) · [↑ Questions · 问题目录](#questions)

<a name="rule-16"></a>

## How can I verify the outcome? · 如何验收操作结果？

| Example · 示例 | What to look for · 观察重点 |
| --- | --- |
| [Queue](https://github.com/Billy775326/frontend-md/wiki/UX) · [监测任务](https://github.com/Billy775326/frontend-md/wiki/UX-zh-CN) | Retry and verify the record ID · 重试后核对原编号 |

[16. Acceptance](https://github.com/Billy775326/frontend-md/blob/main/UX.md#16-acceptance) · [↑ Questions · 问题目录](#questions)
