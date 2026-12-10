# 2026-12-10 12:00 facts

## Topic
Anthropic / claude.dev 博文《Unhobbling agent harnesses》（作者 Lance Martin，2026-12-08）：列出若干 harness 反模式——为弱模型打的结构补丁，在前沿模型上常只加成本。客服台玩具基准：验证仪式约 +23% 成本（44 张单均摊，准度无提升）；逐步评审约 +89%；强制委派专员约 +55%；助推词约 +11%。Claude Code 对 Opus 5 / Fable 5 删掉八成以上系统提示，编码评测无可测掉分。6,000 vs 40,000 token 班次预算：后 5 张单 41% vs 100%。附 harness-audit / prompt-audit。本次按官网博文核对，未重跑。

## Primary sources
- https://claude.dev/blog/unhobbling-agent-harnesses/
- 讨论/转述：X 上多家转述（如 @orangercat、@suyuan1711、@hashvibedev）

## Verified facts used
- Verification ritual on support-desk benchmark: tell Opus 5.5 to look order up again after any refund/escalation → ~23% cost up, no performance gain; average across all 44 tickets.
- Reviewer checking every tool call → ~89% cost up per ticket, no accuracy improvement.
- Mandate to delegate fact-finding to specialist (vs available but not required) → ~55% cost up; specialist lookups + Claude often looks up same order.
- Claude Code removed over 80% of system prompt (incl. many fixed rules) for models like Opus 5 and Fable 5, no measurable loss on coding evaluations.
- Comment-density rule replaced "avoid comments by default".
- Undersized token budget: 6,000 for 12-ticket shift with countdown → late-shift (last 5) resolved 41% (37/90) vs 100% (90/90) with 40,000; over 18 shifts.
- Booster "be extra careful on every ticket" → ~11% cost up (extra refund-history check).
- Tools/commands: harness-audit and prompt-audit in claude-api skill /doctor.
- FLT anecdote: with general tools (git + SQL), early Fable 5.2 finished faster and used one-third of the output tokens vs Prove2Me structured platform (context only; not primary claim).

## Not claimed
- Did not re-run benchmarks.
- Did not claim 23%/89% generalize beyond the toy support-desk setup.
- LangChain 52.8→66.5 Terminal-Bench figure appears in secondary commentary; not used as primary claim (not in the Lance Martin post body we verified).
