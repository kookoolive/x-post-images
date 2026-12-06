# 2026-12-06 12:00 facts

## Topic
OpenAI 与 Anthropic 于 2026-12-05 发布联合声明：在测试未发布模型时分别发现保护互联网的部分密码学弱点。弱点在底层数学里且一直存在；不影响 NIST 后量子标准；不是立刻威胁公众。方法与发现时间线未公布。两家将自身系统迁移从几年后提前到 2027 上半年。政府 12 月 2 日声明已提及这些发现。

## Primary sources (retrieved this run)
- @AnthropicAI 2026-12-05 17:21:26 UTC, id 2129264898932899987
  https://x.com/AnthropicAI/status/2129264898932899987
  Text: Joint statement from Anthropic and OpenAI on recent advances in cryptography
  Metrics at fetch: 19615 likes, 6061 bookmarks, 6435057 impressions, 3517 reposts, 2570 quotes, 1800 replies.
  Article: https://www.anthropic.com/news/joint-statement-cryptography (Dec 5, 2026)
- @OpenAI 2026-12-05 17:21:54 UTC, id 2129265016436334731
  https://x.com/OpenAI/status/2129265016436334731
  Text: Joint statement from OpenAI and Anthropic on recent advances in cryptography
  Metrics at fetch: 10684 likes, 3095 bookmarks, 3515221 impressions, 1900 reposts, 1189 quotes, 965 replies.
  Article: https://openai.com/index/joint-statement-recent-advances-cryptography/ (December 5, 2026)
- CISA / ONCD / NSA joint statement, released December 02, 2026:
  https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- NSA press release, Dec. 2, 2026:
  https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/

## Verified facts used in the post
- While testing unreleased models, researchers at OpenAI and Anthropic separately found weaknesses in some of the cryptography that protects the internet.
- The weaknesses are in the underlying mathematics and have always existed.
- These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public.
- Promptly reported to the US government; close consultation on what to disclose and when; the government referred to these discoveries in its December 2 announcement.
- Support speeding the move to post-quantum cryptography: the new standards rely on different math principles that do not share the same weaknesses.
- These weaknesses are also unrelated to Anthropic’s recent papers on lattice cryptography.
- OpenAI and Anthropic are bringing forward the migration of their own systems from several years out to the first half of 2027, with critical systems finishing migration earlier.
- They are not publishing methods or exact discovery timelines; restricted access to the findings; tightened security around most capable models; increasing safeguards around commercial and internal models to prevent them from helping to develop new attacks on widely used cryptography.
- CISA/ONCD/NSA Dec 2: “American SI companies have disclosed discoveries that impact the security of some cryptography currently in use. Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography.”
- NSA Dec 2: “Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use.” Advises NSS owners to immediately accelerate PQC. “This threat, alongside the existing concerns about quantum computing, presents a significant threat to cryptographic systems protecting sensitive information.” “Adversaries are already collecting encrypted information to decrypt once the capabilities become available.” Firmware signatures and hardware roots of trust may be difficult to update.
- Joint statement cites Turing Award-winning cryptographer Shafi Goldwasser writing this week that slowing legitimate research will not prevent adversaries from making similar discoveries. (Cited as the labs’ attribution; this run did not independently excerpt the Fortune essay.)

## Explicitly not used
- Matthew Prince / Cloudflare speculation that RSA or elliptic-curve cryptography is affected, including a since-deleted post about RSA 2048. Not in the official statements.
- Claims that Bitcoin or other cryptocurrencies have been broken.
- Conflation with Anthropic’s recent lattice-cryptography papers (the joint statement says the weaknesses are unrelated).
- Any description of the specific algorithmic weakness, exploit steps, or discovery dates (not published).
- Treating the labs’ first-half-2027 self-migration as a mandatory industry deadline.
- Reading NSA’s harvest-now-decrypt-later sentence as proof that these particular weaknesses can already mass-decrypt live traffic.

## Style
- Slug: not-immediate-threat
- Palette: 深墨灰夜 #101418 + 芽绿 #a3e635 + 暖橘 #fb923c（避开近四档的浅茶纸/浅丁香灰/深岩青/浅雾青）
- Skeleton: 胶囊顶栏 + 芯片 + 巨号标题 + 删除线/信号 + 三数格 + 双栏 + 三栏 + 读数边界 + 判断 + 我的建议 2×2 + 通栏结论
