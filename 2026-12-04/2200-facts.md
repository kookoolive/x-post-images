# 2026-12-04 22:00 facts

## Topic
Qwen4-35B-A3B 开源：名字写的 35B，不是这套权重的全部参数。

## Primary sources (retrieved this run)
- @Alibaba_Qwen announcement (2026-12-04 02:06:17 UTC, id 2128672205282435077): https://x.com/Alibaba_Qwen/status/2128672205282435077
  - Text: Qwen4-35B-A3B is open-weight under Apache 2.0. Native multimodal MoE (35B total, 3B activated), 1M-token native context. Outperforms dense Qwen3.8-27B, and matches Qwen3.8-Flash-Next at ~1/3 the size. Enhanced agentic capabilities; long-document analysis, enterprise knowledge bases, edge deployment. Runs on a single GPU when quantized. Hugging Face and ModelScope links.
  - Metrics at fetch: ~17767 likes, 4973 bookmarks.
- Official model card: https://huggingface.co/Qwen/Qwen4-35B-A3B
  - License: apache-2.0
  - Number of Parameters: 35B with 3B activated, plus 20B n-gram embedding and 2B MTP
  - Mixture Of Experts: 256 experts; 8 Routed + 1 Shared activated
  - Context Length: 1,048,576 natively
  - Default thinking: reasoning_effort="high" and preserve_thinking enabled. Supported levels: xhigh, high, low, off. enable_thinking=False is equivalent to off.
  - Modalities in examples: text, image, video input.
- Hugging Face blog (Dec 4, 2026), collaboration with Qwen Team: https://huggingface.co/blog/qwen4
  - Uses approximate figures that do not match the model card exactly: ~35B main, ~3.8B active per token, ~20.5B PLE, ~56B total. Do not merge with the model-card 3B / 20B / 2B MTP / 57B line.
- Alibaba Cloud Model Studio model page (updated 2026-12-04 02:06:53): https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b
  - Sparse MoE, 35 billion total, approximately 3 billion activated per step, 1-million-token context.
  - Input: Text, Image, Video; Output: Text. Function calling, structured output, web search, deep thinking, explicit/implicit cache supported.
  - Context window 1,000,000. Thinking-mode max output 256K; non-thinking max output 128K.
  - Singapore / International price: Input $0.06, Output $0.36, Input cache hit $0.003, explicit cache creation 5m $0.075 / 1h $0.12, per 1M tokens.
  - China (Beijing) and several Global-scope regions in the same page: Input $0.057, Output $0.339, cache hit $0.003, explicit cache creation 5m $0.071 / 1h $0.113.
  - Batch calls billed at half price (pricing page).
- Alibaba Cloud Model Studio pricing page (updated 2026-12-04 02:42:12): https://www.alibabacloud.com/help/en/model-studio/model-pricing
  - qwen4-35b-a3b, Singapore/International, 0<Token≤1M: $0.06 input / $0.36 output. Context cache enjoys a discount. Same model ID listed for other regions at $0.057 / $0.339.
- Alibaba / 阿里云 news writeup via Sina (2026-12-04 10:35): first mid-size open model in the Qwen4 series. 12 core benches, 10 above Qwen3.8-27B; on DeepSWE, NL2Repo, HealthBench Professional, VideoIndex etc. also above 100B+ Qwen3.8-Flash; ahead of Inkling2 Mini. Apache 2.0. ModelScope + Hugging Face. Do not merge Qwen3.8-Flash with Qwen3.8-Flash-Next.
- @ArtificialAnlys thread (2026-12-04 02:48:56 UTC, id 2128682939198374000): https://x.com/ArtificialAnlys/status/2128682939198374000
  - First small open-weights model in the Qwen4 family, Apache 2.0. MoE 35B total / 3B active, plus 20B n-gram embedding and 2B MTP, 57B parameters in total.
  - Key takeaways at xhigh reasoning effort:
    - Intelligence Index 25, 5 points ahead of similar-size models: Inkling 2 Mini (26B A5.4B), Nanbeige4.3-33B and Qwen3.8 27B (xhigh) all score 20. Ling-3.2-air (124B A5.5B) scores 23. First model to score higher is Qwen3.8-Flash-Next (176B A6B, 28).
    - Most intelligent model with under 5B active parameters.
    - Largest gains over Qwen3.8 27B: Terminal-Bench 4.1 (+16), CritPt v2 (+10); only material regression HLE-Diamond (-4). Among similarly sized models, leads on AA-Briefcase (1,486 Elo).
    - Costs $0.55 per Intelligence Index task, ~6x less than Qwen3.8 27B ($3.53), about the same as Inkling 2 Mini ($0.59) and Qwen3.8-Flash-Next ($0.57), despite using more output tokens. First-party pricing $0.06/$0.36 per 1M input/output, $0.003 cache hit.
  - Context window 1M (up from 256K for Qwen3.8 27B). Multimodal: text, image, video in, text out.
  - Follow-up 2128682943690465434: Pareto frontier of Intelligence vs Total Parameters and vs Active Parameters; no model with fewer total (57B) or active (3B) scores higher. Next on both frontiers is Qwen3.8-Flash-Next (176B A6B, 28).
  - Model page: https://artificialanalysis.ai/models/qwen4-35b-a3b
  - Weights: https://huggingface.co/Qwen/Qwen4-35B-A3B
- ModelScope: https://modelscope.cn/models/Qwen/Qwen4-35B-A3B

## Intentionally not used / do not mix
- HF blog ~3.8B active / ~56B total with the official model-card 3B / 57B line.
- Official "matches Qwen3.8-Flash-Next" (Qwen's own benches) with AA Intelligence Index 25 vs 28.
- Alibaba's "beats Qwen3.8-Flash" (100B-class, official benches) with Flash-Next 176B.
- Today's 12:00 Anthropic Terraform provider / state plaintext.
- Yesterday's Bedrock Managed Agents / ZDR.
- AA Codex telegraphic-reasoning harness comparison (use as quote-repost candidate, not the daily topic).
- This run did not run the model.
