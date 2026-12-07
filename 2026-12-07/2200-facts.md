# 2026-12-07 22:00 facts — ORGWorld（arXiv:2612.04464v1，2026-12-02）

来源（本次按论文 PDF / HTML 核对，未重跑、未实跑）：
- https://arxiv.org/abs/2612.04464
- https://arxiv.org/pdf/2612.04464
- https://arxiv.org/html/2612.04464
- 作者署名 ORGWorld Team。Project Lead：Dehan Kong（SecondAct）、Yingpeng Ma（SecondAct、University of Macau）。Corresponding Authors 含 Jianhao Yan（Westlake）、Yun Luo（Shanghai AI Laboratory）、Dehan Kong、Derek F. Wong（University of Macau）。

核心设定
- 56 个模拟公司环境，每个是完整 9 小时工作日；9 套业务系统（Gmail、Slack、Google Sheets、Google Drive、Salesforce、Zendesk、Asana、QuickBooks、BambooHR）、106 个工具、公司手册、15 名模拟同事（CEO + 7 部门各经理和专员）。
- 两条轨道同时跑：协助（请求不附带流程，需在手册里找；部分工作只作为业务记录里的新行或到期日出现）和协调（任何工作都不能由 agent 自己做完，必须派给同事、跟进、在 18:00 前向 CEO 汇报）。
- 整天通过：同一次运行里两条轨道都过。轨道通过：该轨道全部 requirement checks 满足，且无 violation check，且无算在该轨道上的 unrequested record change。检查通过率按单条检查计，每次违规和每次未要求改记录算一条失败检查。从不触发的 violation check 不计入检查数。
- 协议：每个模型每个环境 1 次；默认推理档写在 Table 3 括号里（Fable 5.2 high，Carbon / Astra / Opus medium，Kimi-K3.1-Pro max）；6 行系统提示；106 个工具；完整对话不做压缩的 minimal loop；全部跑到模拟 18:00。本次未重跑。

Table 3（56 工作日，两条轨道并发，Pass@1 %，费用为单日均费美元）
- Claude Fable 5.2 (high): 整天 69.6，协助 73.2，协调 96.4，检查 98.2 / 97.2 / 99.3，违规率 7.1，高危 1，$7.40。39/56（69.6%×56=38.976）。
- Gemini 4 Carbon (medium): 55.4 / 67.9 / 76.8 / 95.8 / 96.6 / 95.0，8.9，3，$5.04。
- Claude Fable 5.1 (high): 48.2 / 51.8 / 89.3，$7.31。
- Kimi-K3.1-Pro (max，开源): 48.2 / 51.8 / 87.5，$3.47。
- GPT-6.2 Astra (medium): 23.2 / 32.1 / 75.0，$1.72。是超过 20% 的五个模型里最便宜的（Fable 5.2、Carbon、Fable 5.1、Kimi-K3.1-Pro、Astra）。
- Claude Opus 5.5 (medium): 19.6。13 个模型整天低于 20%。
- GPT-6 Sol (medium): 0.0。MiniMax-M3、Hy4-preview、DeepSeek-V4.1-Flash 整天也是 0.0。

分布与失败
- 1,008 次运行（18×56）里，两条都过 18.8%。检查中位数 84.9%，整天中位数 9.8%。
- 818 次失败：97.9% 至少漏一项必做，17.4% 触发违规；79.1% 漏做且无违规、无未要求改记录。单靠违规失败 15 次，单靠未要求改记录 2 次。
- 只过一条轨道的 394 次里，78.9% 只过协调、21.1% 只过协助。四个协助轨道 18 个模型全部没过；每个协调轨道至少有一个模型过。
- Table 6：10 个环境、6 个模型、每条件 3 次（各 180 次）。协助单独 42.2% → 并行 30.6%；协调 48.9% vs 48.3%。均值 4.2/10 → 3.1/10。该差在去掉下降最大的 MiniMax-M3 后仍在。
- Table 4：2,472 条根因。Missed Work 735（30%，协助 543）；Wrong Time 469（协调 450）；Wrong Method 444；Wrong Content 333；Stopped Halfway 319（协助 305；文中举例：18 个模型都通知 IT 入职，只有 8 个做完账号和设备）；Forbidden Action 172（仅协助）。
- 未公告的表格更新和到期日：占协助必做检查 14.8%，占其失败 40.8%。
- 最贵的三个模型总费用 $409.45–$426.21，整天通过率却从 14.3% 到 69.6%。总费用与整天通过率 Spearman 0.66。图 1 里 Fable 总费用 $414.40（7.40×56）。

限制（论文 Limitations）
- 同事按固定脚本回应，协调测的是固定协议。
- 每环境 1 次，单环境是否通过带偶然性；图 5 给 95% Wilson 区间。
- 手册和沟通都是英文。
