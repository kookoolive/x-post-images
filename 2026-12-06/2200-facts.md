# 2026-12-06 22:00 facts

## Topic
Microsoft Research 等机构的论文 Freehand（arXiv:2612.02442，2026-12-01）：极简 agent harness（约 200 词运行时说明、一个 bash、可自行编辑的对话历史、每轮资源计量）在 11 个前沿模型设定上，分数和单任务成本都优于各家官方套件（Codex、Claude Code、Gemini CLI）。均分高 5.1 分，相对官方套件的均成本低 49%（$3.73 vs $7.34）。但不要据此说「官方 harness 可以扔掉」：同一篇在 Terminal-Bench 4 上测弱一档模型，官方套件反而高 5.1 到 6.7 分，结论是反的。

## Primary sources (retrieved this run)
- Paper HTML: https://arxiv.org/html/2612.02442
- Paper PDF: https://arxiv.org/pdf/2612.02442 （本机已用 pdftotext 抽出 /tmp/freehand/paper.txt）
- Project page: https://microsoft.github.io/FreeHand/
- Code: https://github.com/microsoft/FreeHand
- 标题：Freehand: The Bitter Lesson Comes to Agent Harnesses
- 作者：Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Bohan Zhuang, Jihua Zhu, Chong Luo（西安交大 / 浙大 / 复旦 / Microsoft Research；部分工作为 MSRA internship）
- 本次未发现 Microsoft Research 官方 X 宣布帖。本次未实跑 Freehand 或对照 harness。

## Verified facts used in the post

### 设计（论文摘要、第 3 页、Table 1、项目页）
- 一条规则：给模型一个 shell、它自己的记忆、一个计量器，其余决定交给模型。
- 约 200 词提示只描述运行时怎么工作，不规定工作流、行为规则或运行中提醒。Table 1 静态前缀写成 ∼0.35K。
- 唯一工具：bash(command, timeout_s?)；每条命令的超时由模型自己设。
- 对话历史是环境里一份可编辑文件（提供方原生消息格式），模型用同一个 bash 自行裁剪、压缩、落盘；没有按固定阈值自动压缩。
- 每轮结束后 harness 只汇报上下文大小、token、费用、已用时间，不告诉模型该怎么做。
- Table 1 对照（静态前缀 / 默认工具数）：Codex CLI ∼15.1K / 23；Gemini CLI ∼9.5K / 16；Claude Code ∼8.5K / 22；DeepSeek Harness ∼6.5K / 34；OpenCode ∼5.2K / 10；Pi ∼1.2K / 4；Freehand ∼0.35K / 1。
- 论文写明：只给 bash 不够。mini-swe-agent 同样只有 bash，但仍写死工作流、超时和历史，分数更低、成本更高。

### 评测设置（第 4.1 节）
- 五个域、三个前沿模型家族、11 个设定，全部是 high reasoning effort：
  - Terminal-Bench 4：63 题，5 轮
  - Terminal-Bench Science：70 题，3 轮
  - Agents' Last Exam（ALE）：105 题，3 轮
  - OSWorld 2.1：108 题，3 轮
  - AutomationBench：600 题，2 轮
- GPT-6-astra 和 Claude Opus 5.5 跑完全部五个基准；Gemini 4 Carbon 只跑 Terminal-Bench 4。所以是 5+5+1=11。
- 对照：各模型官方套件（Codex / Claude Code / Gemini CLI）；OpenCode、Pi、DeepSeek Harness 出现在 10 个 GPT/Opus 设定里；mini-swe-agent v2.4.6 只在 Terminal-Bench 4、且只用 GPT-6-astra。
- 191 轮前沿评测（按题量 2–5 轮）；Freehand 跨轮分数 SD 为 0.2–4.0 个百分点。弱档 30 轮是另评的，不要和 191 混用。
- 所有 harness 钉在评测时的最新默认版本，相同容器和官方校验器。Freehand 在全部模型和基准上用同一套提示和接口，没有按模型或域调参。
- 成本按统一价目表（Appendix C）。时间是归一化后的每任务净运行时间（Appendix H）；17–62% 更慢来自同机、同 API、同时段的对照重跑（Appendix H.2），不要和 Table 2 里已经归一化的分钟数混成同一组数。

### 11 个前沿设定主结果（Table 2 + 第 4.2 节）
相对官方套件（Codex、Claude Code、Gemini CLI）：11 个设定上分数和单任务成本都更好；均分高 5.1 个百分点；均成本低 49%（$3.73 vs $7.34；各设定降幅 −30% 到 −74%）。最高分差写明：OSWorld 2.1 Astra +7.9，Terminal-Bench 4 Carbon +7.6，Terminal-Bench 4 Opus +7.0。

**不要把下面这组 10 设定平均数和上面的 49% / $3.73 混用。** 第 4.2 节 Figure 3 是 GPT-6-astra + Opus 5.5 的十个设定（不含 Carbon）：Freehand 63.2%，官方套件 58.4%，Pi 59.3%，DeepSeek Harness 57.4%，OpenCode 56.8%；单任务成本 $3.23（对官方 $6.70、Pi $4.49、DeepSeek $12.76、OpenCode $5.16）；归一化时间 31.7 分钟（对 OpenCode 32.0、官方 33.0、DeepSeek 35.1、Pi 36.5）。

Table 2 关键对照（官方 vs Freehand，分数 / 美元）：
- TB4 Astra：Codex 54.6 / $5.88 vs Freehand 57.1 / $3.12；同设定 mini-swe-agent 53.7 / $4.21
- TB4 Opus：Claude Code 54.9 / $4.91 vs 61.9 / $3.38
- TB4 Carbon：Gemini CLI 49.5 / $13.72 vs 57.1 / $8.76（时间 108.1 vs 107.9，几乎打平，不要拿这一行说「快很多」）
- Science Astra：Codex 58.1 / $12.99 vs 63.8 / $7.71
- Science Opus：Claude Code 54.3 / $12.86 vs 55.2 / $8.16（分差只有 0.9，不要写成大幅领先）
- ALE Astra：Codex 63.6 / $4.45 vs 67.5 / $1.92
- ALE Opus：Claude Code 62.2 / $2.29 vs 66.5 / $1.16
- OSWorld Astra：Codex 68.3 / $14.94 vs 76.2 / $3.96（12.0 分钟 vs 23.2）
- OSWorld Opus：Claude Code 74.9 / $7.49 vs 80.1 / $2.09（15.5 分钟 vs 28.2）
- AutomationBench Astra：Codex 44.8 / $0.89 vs 49.5 / $0.56
- AutomationBench Opus：Claude Code 47.9 / $0.27 vs 54.4 / $0.19

### 弱一档会反转（第 5.2 节、Figure 5、Table 7；只在 Terminal-Bench 4、各 5 轮）
官方套件在三个弱档模型上都更高：
- GPT-6 Sol：Codex 34.9% vs Freehand 29.2%，高 5.7 分。成本上 Freehand 低 60%（$0.97 vs $2.42）
- Claude Sonnet 5.5：Claude Code 41.6% vs Freehand 34.9%，高 6.7 分。成本接近（$1.75 vs $1.70）
- DeepSeek V4.1 Flash：DeepSeek Harness 28.9% vs Freehand 23.8%，高 5.1 分。这是自托管部署，论文省略 API 费用。

前沿侧同一套 TB4 上顺序完全反过来：Astra +2.5（57.1 vs 54.6）、Opus +7.0（61.9 vs 54.9）、Carbon +7.6（57.1 vs 49.5）。

同一份 DeepSeek Harness 0.2.2rc2：在 V4.1 Flash 上比 Freehand 高 5.1 分，在 Astra 上低 6.0 分、Opus 上低 4.4 分。论文据此说反转反映的是模型能力，不是这套 harness 本身写得差。

### 机制（可用，但单次轨迹要标明是单次）
- 消融：准确率增益主要来自去掉规定好的工作流和工具；进一步省成本来自自行管理记忆。
- 项目页/论文定性例子是单次轨迹，不是平均值。若要用，必须写「单次」：
  - TB4 ctr-optimization：mini-swe-agent 写死 30 秒超时，轮询 334 步、403 次调用、$70.77；Freehand 单次等待最长 24 分钟，42 次调用、$2.28
  - OSWorld 2.1 Task 065 / Astra：Codex 430 次调用、$57.45，订票失败；Freehand $9.95 订到
- 不要把单次轨迹的美元数写进「平均成本」里。

### 安全边界（Impact Statement）
- 像任何有 shell 的 agent 一样，Freehand 设计上要跑在隔离容器或虚拟机里，凭证范围收窄；论文实验都是这样跑的。
- 论文主张：怎么解题交给模型，权限和沙箱由执行环境强制，不要靠提示词规则来当边界。
- 不要写成「已经可在生产无沙箱使用」，也不要写「没有安全考虑」。

## Explicitly not used
- 把 $3.23 / $6.70（十个 GPT+Opus 设定）和 49%、$3.73 / $7.34（相对官方套件、11 个设定）混成同一组。
- 把 17–62% 更慢套到 Table 2 每一行（Carbon 那行几乎一样慢）。
- 把 Hugging Face 日榜、转述帖里的星标数、或「15,000 tokens vs 350」等未经论文核对的数字写进正文。
- 把单次订票/超时例子当成平均结果。
- 声称 Microsoft 官方 X 账号发过宣布帖（本次没找到）。
- 把 GitHub 仓库写成已经广泛采用（本次看到的页面是 0 stars，且该数字会变，不要写进正文）。
- 未实跑，不要写「我跑过/我复现过」。

## Style
- Slug: flip-on-weaker
- Hook：11 项里分数和成本都赢过官方套件，不能据此说官方 harness 可以扔掉；弱一档模型上官方套件反而高 5.1 到 6.7 分。
- Palette: 背景浅云灰蓝 #dce6f0（细竖纹+绛紫/杏金光晕），强调深绛紫 #4a1840，点缀杏金 #e8a317，卡面 #f7faff，墨字 #14141a；整卡 1500×2000，无内部 zoom
- Skeleton: 胶囊顶栏（MICROSOFT RESEARCH / FREEHAND · ARXIV 2612.02442 / 2026-12-01）+芯片（11 个前沿设定 · high reasoning / 弱档结论只来自 Terminal-Bench 4 / 本次未实跑）+巨号标题（杏金下划「弱一档上会反转」）+删除线「11 项全赢，官方套件可以扔掉」/绛紫信号「弱档模型上，官方套件反而高 5.1 到 6.7 分」+三数格 11/11 / +5.1 分 · 成本 −49% / 弱档 5.1–6.7 分（第三格杏金边高亮）+双栏（前沿 TB4：Astra +2.5、Opus +7.0、Carbon +7.6 高亮 / 弱档 TB4：Sol −5.7、Sonnet −6.7、Flash −5.1）+三栏（只给 bash 不够，mini-swe 仍更差 / $3.73 vs $7.34 不要和 $3.23 混用 / 沙箱和权限留给环境，不是提示词）+读数边界左边条+绛紫左边条判断带+我的建议 2×2+绛紫底通栏结论
