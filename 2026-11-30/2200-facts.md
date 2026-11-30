# 2026-11-30 22:00 facts — Situational Awareness LP Letter 5 / Anthropic internal Claude use

## Sources
- Situational Awareness LP, Letter 5, Q3 2026, dated November 24, 2026 (circulated investor letter; confidential on its face). Figures below were checked against the letter's body, footnote 11, and Figure 29 caption/chart labels. This run does not republish or link the PDF.
- Public write-up of the same circulated figures: https://agenticfeed.io/anthropic-internal-claude-use-situational-awareness-estimate/ (dated 28 Nov 2026)
- Viral circulation post (2026-11-28 05:47 UTC): https://x.com/deedydas/status/2126553596762497485
  Text quotes the letter: "We estimate the total compute used for Anthropic's internal use of Claude is 1/3rd of worldwide usage". Metrics at retrieval (~2026-11-30 04:05 America/Los_Angeles): 7,987 likes, 440 reposts, 201 quotes, 2,607 bookmarks, 1,131,739 impressions.
- Official Anthropic research page, 16 Oct 2026: https://www.anthropic.com/research/employment-at-anthropic
  "How employment is changing at Anthropic" (Nathan Wilmers, Regina Catipon, Maxim Massenkoff, Peter McCrory). Hours figures below that are marked official were checked on this page this run.

## What the letter itself says about the $420M / "one-third" figures
Footnote 11 (paraphrase, not a long quote): all estimates of internal spend at Anthropic are the fund's own, triangulated from a few data points. The letter says Anthropic disclosed in its S-1/A that internal usage at list prices surpassed personnel expense excluding stock-based compensation in April 2026, and that usage at list prices rose more than 250x from January to September. Separately, Anthropic published interactive agent hours per human hour, for all employees and for researchers, through late August, and said that all agent hours (including autonomous usage) passed human hours in March. The fund then combines those facts with assumptions about the path of list prices over the year and the relative cost of interactive and autonomous usage, to produce a point estimate and a range. Figures after August are extrapolated at the growth rate OpenAI reported for its own spend per researcher from August to October.

Figure 29 (chart labels as read from the letter; Q3 2026 dollars per month):
- Total compute and infrastructure: $3.29B a month
- Training and experiments: $1.91B
- Serving external users: $961M
- Anthropic's own Claude usage: $420M, labeled 13% of compute
- First half of 2026 total shown as $1.49B a month; internal Claude usage labeled $44.1M
- Caption (letter's wording, already widely circulated): the fund estimates "the total compute used for Anthropic's internal use of Claude is almost half the total compute needed for serving all of Anthropic's external revenue, i.e. >1/3rd of worldwide Claude usage is just Anthropic internal use (one company!)."
- Sources listed on the chart: Anthropic S-1 and S-1/A; Anthropic, How employment is changing at Anthropic (October 2026); SALP estimates. The letter states that Anthropic's own Claude usage is the fund's estimate, with a range of 5 to 27% of third-quarter compute.

Arithmetic on the chart's own point estimates (this run):
- 420 / 3290 ≈ 12.8%, consistent with the 13% label
- 420 / (420 + 961) = 420 / 1381 ≈ 30.4% of the two "running Claude" bars
- 420 / 961 ≈ 43.7%, consistent with "almost half" of external serving
- The ">1/3rd of worldwide Claude usage" line is the fund's framing of that internal-vs-external serving split, not a census of every Claude token worldwide independently counted.

Body point 2 (separate from the Q3 13% point estimate): the letter says Anthropic's publicly released data implies something like ~15% of total September compute was dedicated to internal serving of Claude models. Do not collapse 15% (September, "implies") with 13% (Q3 point estimate).

## Official hours on Anthropic's Oct 16 page (checked this run)
- Key finding: "By August interactive AI agent hours outnumbered employees' six to one."
- Body: in March 2026, "the sum of autonomous and interactive agent work hours leapt past human work hours for the first time."
- Figure 2: by August, employee-directed agents "worked 6 times as many hours as their human handlers."
- Figure 2 note (verbatim sense): limited to employee-directed interactive sessions, subagents pooled; agent runtime includes inference and active tool use, but excludes any wait longer than 30 minutes; human work hours = headcount × assumed 40 hours per week.

The letter also writes "19 hours per researcher hour" by late August, "up from about 0.2 in February." This run did not find 19x or 0.2 in the public text of the Oct 16 page. Do not present 19x / 0.2 as independently verified official figures.

## Other letter claims — use carefully
- Token spend by lab employees "roughly doubling every month"; 90th percentile "millions per month"; "average" researcher "may have recently crossed ~$1M/month." These are the fund's readings, hedged in the letter itself.
- Code shipped per researcher ">45x" vs an earlier baseline: letter claim about "the labs," not a figure this run checked in an Anthropic filing.
- Fortune 500 average <0.1% of opex on AI; Stripe about 1%; footnote: even Anthropic's top 10 Fortune 500 customers spend <1% of expenses on Claude (attributed to Anthropic roadshow).
- The fund writes that its own management-company budget has ramped to >10% of opex on AI, and (elsewhere in the same letter / public coverage) that Anthropic is its largest private position. Treat as a conflict disclosure, not a fact about Anthropic's books.
- Do not conflate S-1/A "personnel expense excluding stock-based compensation" (April, as cited by the letter) with a later letter sentence about a wage bill "including stock."

## Boundaries / do not overclaim
- $420M, 13%, "one-third," and 5–27% are the fund's estimates, not numbers Anthropic has published as a compute split.
- Do not write "a third of the world's AI compute." The letter's denominator is Claude usage / Claude serving compute, and even that is the fund's framing.
- This run did not independently open Anthropic's S-1/A. The 250x and April payroll-ex-SBC claims should be attributed as what the letter says the filing disclosed.
- Do not link or attach the leaked letter PDF in the post, card, or public repo.
- Letter dated Nov 24; the chart spread on X on Nov 28.

## Related X posts (engagement)
- Quote candidate: https://x.com/deedydas/status/2126553596762497485
- Like/comment: https://x.com/addyosmani/status/2126789804600029549 (1,805 likes at retrieval; agents / 10-100x ambition)
- https://x.com/simonw/status/2126735062469370191 (944 likes; code-driven illustrations vs image models)
- https://x.com/emollick/status/2127112175215136807 (890 likes; Left to Solve / open math problems)
- https://x.com/HamelHusain/status/2127273596116771080 (396 likes; evals / verification)
