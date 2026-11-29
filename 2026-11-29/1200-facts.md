# 2026-11-29 12:00 facts — Liquid AI d1.3-ultra

## Sources (primary only)
- Liquid official post (2026-11-27 17:57 UTC = 2026-11-28 01:57 Asia/Shanghai): https://x.com/liquidai/status/2126374995399975380
  Full text from note_tweet. Metrics at retrieval (~2026-11-29 10:10 Asia/Shanghai): 1671 likes, 123 reposts, 96 quotes, 144 replies, 623 bookmarks, 5,431,715 impressions.
- Artificial Analysis confirmation: https://x.com/ArtificialAnlys/status/2126382006506332456
  Full text from note_tweet. Metrics at retrieval: 263 likes, 21 reposts, 18 quotes, 40 replies, 57 bookmarks, 38,833 impressions.
- AA follow-up on cost (same thread): https://x.com/ArtificialAnlys/status/2126382017168454054
  "d1.3-ultra costs $133 per one million Artificial Analysis Decision Index tasks, matching the same input token cost as d1.2-ultra at $0.042 per 1M input tokens, with no charge for output"
- AA Paperclip follow-up: https://x.com/ArtificialAnlys/status/2126382010256298040
- AA Omniscience follow-up: https://x.com/ArtificialAnlys/status/2126382013573947899
- AA model page (retrieved this run): https://artificialanalysis.ai/decision-models/d1-3-ultra
- Liquid console: https://console.liquid.ai/
- Liquid docs at retrieval still list d1.2 / d1.2-ultra, not d1.3-ultra: https://docs.liquid.ai/lfm/models/d1 and https://docs.liquid.ai/api/guides/decisions
- No d1.3-ultra blog post on liquid.ai at retrieval (latest decision-model blog is d1.2, 2026-11-16).

## Official Liquid claims (from the X post only)
- Release: d1.3-ultra, "our most powerful decision model, recursively improved from d1-ultra."
- "#1 on @ArtificialAnlys decision index 2.1. (76.4)"
- Improvements vs d1.2-ultra:
  - Better decisions overall: improvements across our internal suite of 100+ benchmarks
  - Decisions that follow a policy, a guide, or a contract
  - Knowledge and hard questions refusal when unsure
  - Trained on a much wider range of inputs: real scanned documents, receipts, tables and long reports, dates in local formats, more languages, and planted instructions in the input treated as data
- New capabilities:
  - Rankings: order a set of options, or return the top k
  - Extraction: extended to numbers/dates read straight from pictures and audio
  - Spans: extended to time spans in audio — where in a clip something is said, with start and end times
- Availability: "available today in Liquid console"; "Openrouter: soon"; "Vercel: soon"

## Artificial Analysis claims
- Ties Bison 31B for #1 on Decision Index v2.1 "at 60% lower Cost per 1M Tasks"
- Score 76; same score as Bison 31B; 1-point improvement over d1.2-ultra
- AA-Paperclip 77, leading decision model, +1 over d1.2-ultra; first-party private benchmark for decision-making and extraction
- AA-Omniscience-Decision 66, equal with Gemini Decision 1, +5 over d1.2-ultra
- $133 per one million Decision Index tasks; sits on Capability vs. Cost Pareto frontier
- Context window in the AA tweet: 64K tokens
- Pricing: $0.042 per 1M input tokens, no charge for output
- Multimodality in the AA tweet and model page: text and image input (AA does not mention audio)
- Providers: Liquid AI first-party API
- AA follow-up: $133 matches the same input token cost as d1.2-ultra

## AA model page (retrieved this run)
- Decision Index: 76, #1 / 27
- Cost: $133 per 1M tasks, #11 / 27; median $137
- Time: 191 ms per task, #13 / 27; median 192 ms
- Context window: 66k tokens (differs from AA tweet 64K — do not synthesize one exact number)
- Input price: $0.042 per 1M tokens
- Input modality: text and image
- Decision models billed for input tokens only; language models for input and output
- Index is a weighted average of Decision Score on AA-Paperclip, EvalSafe-O*NET-AA, When2Call, AA-Omniscience-Decision v1.1, HLE-MultiChoice v1.1, and Symmetry Score on AA-Symmetry v1.1
- Do not cite BenchLM or secondary blogs for unrounded component scores (76.4 vs 75.9 etc.) unless independently read from AA's own table. This run did not retrieve AA's full unrounded table; do not claim Bison is 75.9 from a mirror.

## Boundaries
- 76.4 is Liquid's official post body; 76 is AA's tweet and model page (integer, tied with Bison 31B). Do not say "AA verified 76.4". Do not present the two numbers as two separate gains.
- 60% lower cost is vs Bison 31B, per million index tasks, not a discount on the $0.042 unit price. Unit price is unchanged vs d1.2-ultra (AA follow-up).
- Internal 100+ benchmarks are Liquid self-report, not AA numbers.
- Audio extraction / audio time spans are Liquid official claims (also mentioned by team member @Aurelien_L_). AA's model details only list text and image. Do not write that AA confirmed audio input.
- Context: AA tweet 64K, AA model page 66k, d1.2-ultra docs 65,536. Do not pick one exact number for d1.3-ultra.
- Docs and the Liquid blog had not been updated to name d1.3-ultra at retrieval time. Availability is the official post (console / first-party API) plus AA ("Liquid AI's first-party API"). OpenRouter and Vercel are still "soon".
- This is a decision model, not a new general chat flagship.
- Do not use secondary articles (alfw.ai, sulat, chainaiwire, benchlm) as fact sources in the post.
