# 2026-12-05 22:00 facts

## Topic
Z.ai GLM-5.4 在 Artificial Analysis Intelligence Index（max 档）得 42 分，比 GLM-5.3 的 32 分高 10 分；但 AA-Omniscience 上幻觉率从 39% 降到 12%，很大程度是因为答题率从 60% 降到 36%，准确率反而从 32% 掉到 26%。不要把「幻觉少了」读成「更准了」。

## Primary sources (retrieved this run)
- @ArtificialAnlys (2026-12-04 18:52:09 UTC, id 2128925339179221033): https://x.com/ArtificialAnlys/status/2128925339179221033
  - Full text retrieved this run. Metrics at fetch: 927 likes, 107 bookmarks, 66072 impressions, 49 reposts, 16 quotes, 40 replies.
- AA model page: https://artificialanalysis.ai/models/glm-5-4
- Official research blog (2026-11-23): https://z.ai/blog/glm-5.4
  Title: GLM-5.4: Toward Generalized Coding with Our First Loop Transformer
- Official docs: https://docs.z.ai/guides/llm/glm-5.4
- Official pricing: https://docs.z.ai/guides/overview/pricing
- @Zai_org API announcement (2026-12-02 04:09:26 UTC, id 2127978422441767192): https://x.com/Zai_org/status/2127978422441767192
  - Text: GLM-5.4 API is now available on Z.ai API Platform and across partner ecosystems. Stronger performance with the Loop Transformer architecture. Pricing remains the same as GLM-5.3.
  - Metrics at fetch: 2153 likes, 211 bookmarks, 345696 impressions, 149 reposts, 168 quotes, 185 replies.

## Verified facts used in the post

### AA Intelligence Index (max reasoning effort)
- GLM-5.4 scores 42, up 10 points from GLM-5.3 at 32.
- That puts it between Qwen4 Max (xhigh, 43) and Step 5 (40).
- AA model page: GLM-5.4 (Max) is #54 / 99; below average among models with a blended price above $1 per 1M tokens (median: 43). Do not treat 42 as a tier-leading score.
- Index version on the model page: Artificial Analysis Intelligence Index v5.0.2, nine evaluations: AA-Briefcase v1.1, AutomationBench-AA, Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf, HLE-Diamond, CritPt v2 (Hard Subset), Terminal-Bench-Science 0.1.
- AA page: default effort is max. All AA scores in the announcement are at max reasoning effort. Do not call them the only available effort.

### The hook: AA-Omniscience
- From the AA post, verbatim mechanism: "Fewer hallucinations but more questions skipped: On AA-Omniscience, GLM-5.4’s hallucination rate falls from 39% to 12% - however, it is partially driven by the model answering less questions (down to 36% answer rate from 60% for GLM-5.3). The model’s overall AA-Omniscience score rises from 6 to 17 despite accuracy falling from 32% to 26%."
- AA model page (this run): AA-Omniscience v1.1 Accuracy 26.03%; Non-Hallucination Rate 88.06% (consistent with 100% − 12%).
- Do not write「更少幻觉就是更准」. The overall score went up while accuracy went down, because it answered fewer questions.

### Other AA subscores (from the AA post, unless noted)
- Image-using evals: HLE-Diamond 18% → 37%; GDP.pdf 11% → 22%. AA writes that GLM-5.4 can inspect figures in HLE-Diamond questions and pages in GDP.pdf documents. Model page lists HLE-Diamond 36.9% — if you cite a single current page figure use 36.9%, and keep the 18%→37% comparison as the AA post's wording.
- CritPt v2 (hard subset) 52%; FrontierCode-AA 2.0 28%; ahead of Kimi K3.1 Pro (max), Qwen4 Max (xhigh) and Step 5 on both. Model page: CritPt 52.0%, FrontierCode 28.2%.
- Terminal-Bench 4.1: Kimi retains a wide lead at 68% versus 46% (model page 46.5%). Do not say GLM leads coding overall.

### Cost (AA post + official price list)
- AA: $5.08 per task versus $5.01 for GLM-5.3, with identical token prices. Input accounts for 93% of GLM-5.4’s task cost. Average input rose from 16.2M to 17.0M tokens per task, driven by AA-Briefcase, where total input rose from 1.6B to 3.9B tokens. That added 24¢ per task; shorter outputs (79k vs 119k tokens) saved 17¢.
- Official pricing page (USD per 1M tokens): GLM-5.4 and GLM-5.3 are both Input $1.4, Cached Input $0.26, Cached Input Storage Limited-time Free, Output $4.4. This matches @Zai_org "Pricing remains the same as GLM-5.3" and AA's $1.40 / $0.26 / $4.40.
- AA page also lists 14.1 minutes per Intelligence Index task for GLM-5.4 (Max) vs 24.1 for GLM-5.3 (max); 123M output tokens over the index vs a comparable-model median around 71.1M (page text). Optional; do not invent other latency numbers. Time-to-first-token 32.29s is on the page if needed, but is not the hook.

### Architecture and product (official blog / docs, not AA's eval)
- Official blog dated 2026-11-23. GLM-5.4 is Z.ai's first flagship built on the Loop Transformer architecture.
- Official: a Loop Transformer runs a group of weight-shared layers for multiple iterations. GLM-5.4 loops 28 layers of the GLM-5 base model for two iterations. Blog section title: "Architectural Modifications at 750B Scale". AA post also lists "Size: 750B Loop Transformer". Use "官方写的是 750B 规模的 Loop Transformer，对 GLM-5 基座的 28 层做两轮循环". Do not invent a total-parameter figure beyond this official wording, and do not treat 750B as independently counted by this run.
- Official self-claim: "reaching intelligence levels comparable to 2T-3T parameter models." This is Z.ai's own positioning, not an AA result. Do not write it as a third-party finding.
- Official docs: input Video / Image / Text / File; output Text; context 1M; maximum output tokens 128K; model code `glm-5.4`; text parameters consistent with GLM-5.3.
- Official blog (Nov 23) still listed "API (Coming Soon)" and "Open Weights: We plan to open-source the model weights responsibly after completing necessary safety hardening."
- @Zai_org on 2026-12-02: API is now available; pricing same as GLM-5.3.
- AA on 2026-12-04: "The first-party API is live and the weights remain closed currently." / "Proprietary at launch, available through Z ai’s API."
- Do not write that weights have been released, and do not invent a release date. The plan to open-source is official intent after safety hardening, not a completed action.

## Explicitly not used
- VentureBeat or other secondary write-ups about a 30B test-model ablation, unless independently retrieved from the official blog (the blog was not used as a source for that 30B claim in this run).
- Any "I ran GLM-5.4" or unofficial leaderboard screenshots.
- Copilot Fusion / Coding Agent Index (already covered 2026-10-29; used as tonight's quote-repost candidate, not this daily's topic).
- Today's 12:00 Kaplan/loss topic, MedGemma 2, Qwen4-35B-A3B, MiniMax M4, Terraform provider, Bedrock Managed Agents / ZDR.
- AA-PersonalityBench or other page metrics not listed above.

## Style
- Slug: skip-isnt-accuracy
- 标题钩子：少答不是更准
- 删除线：「幻觉率降了，就是更准了」
- 信号：「总分从 6 到 17，准确率却从 32% 掉到 26%」
- Palette: 背景浅茶纸 #efe8dc（细横纹+普蓝/赭石光晕），强调深普鲁士蓝 #0c2d48，点缀亮赭石 #b45309，卡面 #fffaf4，墨字 #14151a；整卡 1500×2000，无内部 zoom
- Skeleton: 胶囊顶栏（Z.AI / GLM-5.4 · LOOP TRANSFORMER / AA Intelligence Index · max 档）+芯片（@ArtificialAnlys · 2026-12-04 / 官方价与 5.3 相同 / 权重目前仍未放）+巨号标题（赭石下划「少答不是更准」）+删除线「幻觉率降了，就是更准了」/普蓝信号「总分 6→17，准确率 32%→26%」+三数格 42 vs 32 / 39%→12% / 答题率 60%→36%（第三格赭石边高亮）+双栏（少答把幻觉率做低 高亮 / 图像两项约翻倍：HLE 18%→37%，GDP.pdf 11%→22%）+三栏（750B Loop，28 层两轮 / 官方自称对标 2T–3T，不是 AA 的结论 / API 已上，权重仍未放）+读数边界左边条+普蓝左边条判断带+我的建议 2×2+普蓝底通栏结论
- 避开近四档配色：浅丁香灰 #e4e0ee / 酒红 #6b1230 / 苔绿 #2d6a4f；深岩青 #11161e / 麦金 #e8b44a / 粉雾 #f9a8d4；浅雾青 #dce9e6 / 靛青 #14344d / 柿橙 #ea580c；深松夜 #0c1c18 / 珊瑚 #ff6b57 / 薄荷 #5eead4。
