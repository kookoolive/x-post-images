# 2026-12-10 22:00 facts

## Topic
OpenRouter《State of AI 2026》（作者 Peter Walker）：2025-12 至 2026-11，3.13 千万亿 token、2090 亿次请求。报告写明 OpenRouter 不是全市场。11 月 agentic API key 发出 79% 的 token（2025 年 12 月 19%），但只占 21% 的请求生成、54% 的花费。

## Primary source
- https://openrouter.ai/state-of-ai/2026

## Verified facts used
- Coverage: 3.13 quadrillion tokens and 209 billion requests, December 2025 through November 2026. "While OpenRouter isn't the whole market".
- By November, agentic API keys were sending 79% of tokens, up from 19% in December 2025.
- February 6: the first day agents used more tokens than humans. Agent-to-human token gap 8.3× in the week of November 23.
- By November: agentic keys 79% of tokens and 54% of spend, while making just 21% of request generations.
- October: average agentic request 86,200 tokens vs about 3,500 for human keys, about 24×. Input tokens made up 99% of agentic usage in October.
- Classifier: score 0 to 1 across a weighted 7-signal classifier (tool-call rate, time gap between requests, turns per request, average input tools). ≥0.5 agentic, <0.25 human, rest mixed. Labels describe how a key behaves, not who is behind it.
- Blended effective rates per million tokens: week of January 5, agentic $1.00 vs human $0.82. Week of November 9, agentic $0.12 vs human $0.41.
- Agentic input tokens read from cache: week of December 1, 2025, 55%; week of November 9, 2026, 91%. Human keys 20% → 27%.
- Uncached input token costs nearly 8× a cached input token; output about 28×.
- Open-weight: 73% of tokens week of November 9, 78% week of November 23, up from 31% week of December 1, 2025. Closed-weight still nearly three-quarters of spend.
- Early January to late November: paid tokens 52×, paid spend 8.4×, average price per token fell 84%.

## Not claimed
- Did not recompute raw logs.
- Did not treat OpenRouter as the whole market.
- Did not say agentic label means a program rather than a supervised person.
