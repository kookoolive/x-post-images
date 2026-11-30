# 2026-11-30 12:00 facts — Gemini 4 Carbon / Argon 价目翻倍

检索时点：2026-11-30 ~10:15 Asia/Shanghai。来源是官方 Gemini Developer API 价目页，不是二手帖。

## Sources (primary only)
- Gemini Developer API pricing（Google AI Studio / ai.google.dev，检索时正文一致）
  - https://ai.google.dev/gemini-api/docs/pricing
  - https://aistudio.google.com/docs/pricing
- 本轮用 WebFetch 拉取上述页面并保存摘录；数字以页面表格为准。
- 检索时未见 Google 官方账号就此次调价发原帖。X 上有一批低互动提醒帖，措辞高度相似，不作为事实来源，也不作为转发候选。

## Official numbers (Paid Tier, Standard, per 1M tokens, USD)

### Gemini 4 Carbon (`gemini-4-carbon`) 与 Gemini 4 Argon (`gemini-4-argon`)
两边在 Standard 档写下了同一组日期价：
- Input：$2.00 through November 30, 2026. $4.00 starting December 1, 2026.
- Output（including thinking tokens）：$10.00 through November 30, 2026. $20.00 starting December 1, 2026.
- Context caching：$0.10 through November 30, 2026. $0.20 starting December 1, 2026. Implicit caching only (explicit caching is not supported).
- Free Tier：Not available。页上写明两款都不在 Free tier。
- 计费口径（两款都有同一句）：Every token the model processes is counted and billed, including thinking tokens and internal tool system instructions and function declarations when using grounding.

检索到的 Markdown 里，Carbon 表前有 “Standard” 标题；Argon 表结构相同。页面未给出可核对的 Batch / Flex / Priority 表格。不要把 Standard 翻倍写成其他推理档也已核到同步翻倍。页上 Paid 总述有 “Batch API (50% cost reduction)”，但没有给出 Carbon/Argon 在 Batch 档的日期价。

### 同一页上，12 月 1 日没有新价的 Gemini 4
- Gemini 4 Neon (`gemini-4-neon`): Input $3.00；Output（含思考 token）$15.00；Context caching $0.15，仅隐式缓存。Free Tier: Not available。价目格没有写 December 1 调价。
- Gemini 4 Hydrogen (`gemini-4-hydrogen`): Input $1.50；Output（含思考 token）$7.50；Context caching $0.075，仅隐式缓存。Free Tier: Free of charge。价目格没有写 December 1 调价。Hydrogen 有一句同样的“每个 token 都计费（含思考 token 和 grounding 时的内部工具系统指令、函数声明）”。

因此：涨完之后，Carbon / Argon 的 Standard 标价（$4 / $20）会高于 Neon（$3 / $15）。这是把两张表放在一起比较的结果，页上没有写成一句广告语。

### 同一天的另一件事：Gemini 2.5 Pro 改道
原文：Gemini 2.5 Pro (`gemini-2.5-pro`) is deprecated and is no longer available to select in Google AI Studio. Effective December 1, 2026, all API requests to `gemini-2.5-pro` will automatically route to Gemini 3.8 Flash (`gemini-3.8-flash`) and be billed at Gemini 3.8 Flash rates.

Gemini 3.8 Flash 付费档（检索时）：
- Input: $0.75 through December 31, 2026. $1.50 starting January 1, 2027.
- Output（含思考 token）: $3.75 through December 31, 2026. $7.50 starting January 1, 2027.
- Context caching: $0.075 / $0.15，以及存储价 $0.50 → $1.00 / 1M tokens per hour，日期同样是 2026-12-31 / 2027-01-01。
- Free Tier: Free of charge。

2.5 Pro 自己的付费档表仍写着 Input $1.25（≤200k）/ $2.50（>200k），Output $10 / $15。改道后按 3.8 Flash 计费，不是 2.5 Pro 标价翻倍。不要把这件事写成「老模型也涨价」。

Gemini 3.6 Flash 付费档也写了 2027 年 1 月 1 日调整（与 3.8 Flash 同结构的 $0.75→$1.50 / $3.75→$7.50）。不要把 1 月 1 日和 12 月 1 日并成一次调价。

### Agent 计费（同一页 “Pricing for agents”）
- Managed agents in Gemini API、Antigravity Agent：模型推理按 Gemini 标准价目计，包括循环里的中间输入和推理 token。预览期内环境算力（CPU、内存、沙箱执行）不另收费。
- 因此，若这些 agent 用的是 Carbon 或 Argon，12 月 1 日起模型 token 按新的标准价走。不要写成「Antigravity 另收一份翻倍费」，也完全不要把这条和 11-29 的谷歌账号封禁事件写成因果关系。

### 范围与时区
- 这是 Gemini Developer API / Google AI Studio 价目。Notes 写明：Prices may differ from the prices listed here and the prices offered on Gemini Enterprise Agent Platform.
- 「starting December 1, 2026」未写时区。同一页把 Search Grounding 每日上限的重置写在 midnight Pacific Time，但不能据此推断调价生效时点。
- Notes 另有一句 “Google AI Studio usage is free of charge in all available regions.” 不要把它和 Carbon/Argon「Free tier 不可用」混成「API 免费」。本帖不展开 Studio 界面是否另计，只坚持 API 价目表上的 Free tier 标注。
- 价目页没有使用 introductory / promo / 试用价 这类词。不要把 $2 / $10 写成「官方所称的试用价」。

## Boundaries
- 不要写成整个 Gemini 4、或 Neon / Hydrogen，从 12 月 1 日起翻倍。
- 不要把 Standard 翻倍推广到未核到的 Batch / Flex / Priority。
- 不要发明调价时区。
- 不要用二手帖的「三天通知」「埋在价目页」等说法，除非自己能从官方公告核对发布时间。本轮只核到价目页现况。
- 不要把 2.5 Pro 改道说成涨价；3.8 Flash 当前付费档比 2.5 Pro 表上的价更低，但这是换模型。
- 不要把 Flash 的 2027-01-01 调价写成明天的事。
- 不要讨论 Vertex 具体数字（本轮未打开 Vertex 价目页）。
- 不要把本账号自动化、排期、规则写进正文。
