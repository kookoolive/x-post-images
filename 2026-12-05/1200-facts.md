# 2026-12-05 12:00 facts

## Topic
Anthropic 首席科学家 Jared Kaplan 12 月 4 日公开预训练 loss 曲线，回应 OpenAI 首席科学家 Jakub Pachocki 用 loss 给前沿设限的提议。文中对照：GPT-4.5 预训练 loss 低于 o3，Anthropic 内部 AECI 却更低；按 loss 设限会先拦住 4.5。

## Primary sources (retrieved this run)
- Anthropic official post @AnthropicAI (2026-12-04 19:21:03 UTC, id 2128932614069444731): https://x.com/AnthropicAI/status/2128932614069444731
  - Text: OpenAI’s @merettm recently shared the pretraining loss trend; CSO Jared Kaplan is sharing Anthropic’s, and discusses advantages and drawbacks of loss as a measure for pacing the frontier.
  - Metrics at fetch: 10166 likes, 3660 bookmarks, 2254749 impressions, 959 reposts, 702 quotes, 637 replies.
  - Article: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
    Title: Measuring model capabilities for pacing the frontier. Dated Dec 4, 2026. By Jared Kaplan, Co-founder and Chief Science Officer, Anthropic.
- Sam McCandlish @Sam_McCandlish (2026-12-04 16:15:28 UTC, id 2128885908955160845): https://x.com/Sam_McCandlish/status/2128885908955160845
  - Full note_tweet retrieved this run. Metrics at fetch: 3801 likes, 2153 bookmarks, 980642 impressions, 369 reposts, 267 quotes, 248 replies.
- McCandlish follow-up to @scaling01 (2026-12-04 20:48:53 UTC, id 2128954716768104668): “Yes, this is across the training run, including pretraining and RL.” Metrics at fetch: 160 likes, 4 reposts, 1 quote, 4 replies.
- Jakub Pachocki @merettm (2026-11-22 17:03:00 UTC, id 2124549218995949967): https://x.com/merettm/status/2124549218995949967
  - Article: https://openai.com/index/perplexity-and-intelligence/ (“Perplexity and Intelligence”). Metrics at fetch: 14246 likes, 7184 bookmarks, 10644510 impressions.

## Verified facts used in the post
- Context: Last month Pachocki published OpenAI’s pretraining loss trend (back to GPT-3.5) and proposed labs adopt “common limits” based on loss and other measurements, not crossing each limit until understanding and monitoring reach a milestone.
- Pretraining loss (often expressed as perplexity) measures raw pretrained LLMs’ ability to compress text. It does not depend on the RL stage.
- Kaplan: loss is an excellent research tool (e.g. forecasting strength after pretraining) but has three drawbacks as the basis for a limit:
  1. Misses a lot of capability. Large-scale RL brought large ECI gains with almost no change in loss.
  2. Easy to game / Goodhart: a lab can make loss look worse without making the resulting model weaker (training schedules, auxiliary/non-cross-entropy objectives, evaluation distribution shifts). Making loss look worse is effectively “free.”
  3. Limiting pretraining loss would incentivize more RL, which he argues may be the more dangerous path for alignment.
- He also writes that loss is still a far better metric for capabilities than total training compute, because algorithmic progress has been swift.
- Datapoint in the article (and McCandlish’s earlier post): most Claude models Anthropic released this year, including ones that have pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs (“the number of calculations in a training run”). In many cases they used considerably less. Increases in AI R&D productivity mean it might even be possible for a developer with no limits on internal progress to remain on the frontier without training models with more than 1e26 FLOPs. Compute remains perhaps the most important resource for AI R&D.
- McCandlish follow-up: the 1e26 figure is across the training run, including pretraining and RL.
- McCandlish’s own post also argues: training compute is a weaker guide to frontier speed than many assume; a huge proportion of recent capability gains has come from better algorithms; pacing should track what models can do and how fast AI is speeding up research; rules that only start at 1e26 can miss really powerful models; since June they have proposed covering large developers’ models from 1e25. These regulation/SB 53 points are in his post, not used as the daily-post hook, and are not treated as independently audited legal findings.
- Figure 1: each lab measures loss on its own codebase; scales cannot be compared, patterns can. “The lowest-loss internal Anthropic model on this plot is our most capable internally deployed model.” Losses for Claude 1, Claude 3 Opus, and Claude 3.7 Sonnet were measured on a near-final checkpoint (not the one released). Claude models dated at internal release, except Claude 1 and Claude 2 at public release. Fable 5.1 dated at an earlier internal version of that model.
- The two labs’ best released models have stayed within about ten points of each other on the AECI — an early sign that loss alone does not determine capability.
- Claude 3.5, 3.6, and 3.7 Sonnet have near-identical pretraining losses, but AECI scores of 130, 133, and 140 respectively.
- Figure 2 note: Claude models are tested at their best internal settings; OpenAI models are from public settings; the two lines are not like-for-like. No ECI data for the unreleased OpenAI model shown in Figure 1.
- OpenAI numbers as stated in Kaplan’s article:
  - GPT-4o and o1 presented as a single point, loss about 0.904.
  - o3 loss 0.902.
  - AECI: GPT-4o 127, o1 142.5, o3 149.
  - GPT-4.5 loss about 0.876 (lower than o3’s 0.902), AECI 137 (vs 149 for o3).
  - A policy limit based on loss would have blocked GPT-4.5 before it blocked o3, despite o3 being more capable according to the AECI.
- METR estimates that OpenAI’s loss has been falling “roughly 4 to 10 times” faster since early 2026, without a comparable acceleration in ECI.
- AECI = Anthropic’s internal version of the Epoch Capabilities Index; it captures progress from pretraining, RL, and whatever else may be invented next. Benchmarks in it are becoming saturated.
- Kaplan’s proposal: in addition to pretraining loss, track overall capability after training (something like ECI); whether models can evade monitors (internal evasion evals); how much AI is speeding up AI research and to what extent humans are still in the loop. A pacing regime needs several measures, plus embedded evaluators with employee-like access. Mentions Dario’s recent essay proposal (delay using frontier-advancing internal models for AI capabilities R&D for a set number of days after training) as complementary, not as the hook.
- Figure 4 alignment-audit / Haiku 5.5–Fable 5.2 comparison is in the article but not used as a headline number (runs were not identical; Fable 5.2 scores highest on evaluation awareness).

## Explicitly not used
- Third-party chart readings not stated in the article text (e.g. claimed Fable 5.2 loss 0.237 / ECI 179.4, Opus 5.5 loss 0.243, unreleased 186.3).
- Dollar-cost estimates for a 1e26 run (e.g. “$157 million”) that do not appear in the primary posts or article.
- This run did not re-plot or independently measure the published charts.

## Style
- Slug: loss-would-block-45
- Palette: 浅丁香灰纸 #e4e0ee + 深酒红 #6b1230 + 苔绿 #2d6a4f（避开近四档的浅雾青/深岩青/深松夜/浅雾杏）
- Skeleton: 胶囊顶栏 + 芯片 + 巨号标题 + 删除线/信号 + 三数格 + 双栏 + 三栏 + 读数边界 + 判断 + 我的建议 2×2 + 通栏结论
