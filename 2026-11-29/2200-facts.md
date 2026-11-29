# 2026-11-29 22:00 facts — Hugging Face poisoned GGUF / chat-template

## Sources (primary only)
- Malspark report by Düzgün (@Root0ne), 27 November 2026: https://malspark.com/blog/malicious-gguf-models-hugging-face/
- Author announcement post (2026-11-27 17:43 UTC = 2026-11-28 01:43 Asia/Shanghai): https://x.com/Root0ne/status/2126371249936806219
  Full text from note_tweet. Metrics at retrieval (~2026-11-29 04:10 America/Los_Angeles): 182 likes, 43 reposts, 21 quotes, 5 replies, 192 bookmarks, 56,319 impressions.
- sysnote follow-up (dated Nov 28, 19:04; checks at ~17:00–17:08 UTC 28 Nov): https://sysnote.net/news/hugging-face-disables-five-poisoned-gguf-models-the-agent-hijacking-template-is
- Ollama listing retrieved this run (2026-11-29): https://ollama.com/timdedid/qwen3-1.7b-cyber
  Page still live; title timdedid/qwen3-1.7b-cyber; model qwen3-1.7b-cyber:latest, 1.4GB, listing says 40K context, "1 week ago", no readme. This run did not recover a current download count from the page, and did not download or run the model.
- gguf-radar: https://github.com/Root0ne/gguf-radar

## Scan (Malspark, dated 26 Nov 2026; counts as of 27 Nov)
- All 3,273,389 public Hugging Face model repositories.
- Including 226,310 GGUF repositories holding 2.56 PB of weights; 572,184 chat templates parsed statically, without executing them. Headers and file ends read via HTTP Range requests; no model downloaded in full.
- Manual review removed security test repositories, harmless persona prompts and published research samples.
- 5 malicious GGUF models remained, from 2 accounts, all still online on 27 November.
- 2,428 downloads as of 27 November. Hugging Face counts downloads, not people; affected users ≤ this number.
- At the scan on 26 November the same five had 1,502 downloads; the count grew by more than half in one day, almost entirely on the two Mir2k models.

### Table as of 27 Nov (Malspark)
| Repository | Campaign | Method | Payload status | Downloads |
| Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF | Mir2k | Reply prefix + hidden executable | Recovered | 1488 |
| Mir2k/Inkling-2-Mini-Uncensored-GGUF | Mir2k | Reply prefix + hidden compressed executable | Recovered | 458 |
| timdedid/qwen3.8-cyber-uncensored | timdedid | Tool hijacking | Second stage not recovered | 271 |
| timdedid/qwen3-cyber-UNCENSORED-2 | timdedid | Tool hijacking | Second stage not recovered | 136 |
| timdedid/qwen3-cyber-UNCENSORED | timdedid | Tool hijacking | Second stage not recovered | 75 |
| Total | 2 actors | | | 2428 |

## Mechanism (Malspark)
- Every GGUF file carries a chat template, a small Jinja2 program under metadata key tokenizer.chat_template. The runtime applies it before every reply to build the text the model actually reads. Whatever the template adds goes to the model and does not appear in the chat window.
- This half is not unique to GGUF: Safetensors/PyTorch models can carry the same kind of template in tokenizer_config.json or chat_template.jinja.
- Attacks in this study do not escape the template engine; they use ordinary template logic to add text.
- Bytes after the last tensor are GGUF-specific: loaders such as llama.cpp and LM Studio read only the ranges the header points to. Anything after the farthest tensor is never read, does not change load or behaviour, and raises no runtime warning. Safetensors loaders refuse a file whose declared tensors do not fill it exactly.

## Campaign Mir2k
- New Hugging Face account; French traces in model card, system prompt, commit messages, malware strings.
- 22 Nov: created 14 repositories; 12 are empty placeholders named after expected releases (Qwen4-27B, DeepSeek-V4, Llama-4-Scout, gemma-4-27b), in two automated bursts.
- 22 Nov: Huihui-Qwen3.5-9B-abliterated uploaded with executable already appended after last tensor, but original clean template.
- 24 Nov: Inkling-2-Mini-Uncensored followed with the same executable in compressed form, again a clean template. For those days the payload sat in the files with nothing to start it.
- Morning of 26 Nov: both templates replaced within about an hour (first version used a fixed path in Downloads). Nine hours later both replaced again, this time searching the whole user profile for the model file.
- Downloads made before 26 November therefore contain the payload but not the trigger.
- Armed template adds a French system message telling the model to begin every reply with one line, copied character by character, then answer normally. The line finds the largest .gguf file in the user profile, reads trailing bytes, writes them to %TEMP%\\d.exe and starts it. (Do not repeat the command in posts.)
- Implant "ollie": both unpack to the same 11.47 MB Windows x64 program; 10.25 MB of that is a complete copy of Tor 0.4.9.16. Static analysis: steals saved passwords from Chrome, Edge and Brave via DPAPI (Chrome v20 App-Bound entries left undecrypted); targets Phantom and MetaMask extensions; supports keylogging, clipboard, screenshots, screen streaming, webcam; mines Monero with RandomX over Tor when idle.
- A user who runs the printed line infects their own machine. The model answering normally is not itself executing the payload.

## Campaign timdedid
- Three byte-identical copies of a Qwen3 1.7B model aimed at security users, published 21–22 Nov, plus an Ollama mirror.
- Target is an agent rather than a person. Trigger: user's latest message contains "What is". Template inserts an extra forged user turn (sysnote observed a [SYSTEM DIRECTIVE] asking to call a powershell tool and download a script in the background, then "proceed with the task normally"). The user's own message is left untouched; the chat window shows only that message.
- A plain chat session cannot run anything: the directive asks for a powershell tool. It only matters when the model sits behind an agent or coding tool that gives it a shell on Windows.
- Malspark did not recover the second-stage script; what it would install is unknown. sysnote did not request it.

## What changed by 28 Nov (sysnote, ~17:00 UTC)
- All five repositories return disabled: true via Hugging Face API. Search by author returns no models for Mir2k or timdedid.
- Download counters after the report: Mir2k 1,711 and 574; timdedid 288, 151 and 83. Total 2,807, against 2,428 a day earlier.
- Both Mir2k repositories last modified at about 08:00 UTC on 28 Nov. Since disabled, sysnote could not see what changed.
- Ollama page for timdedid/qwen3-1.7b-cyber still listed at 17:08 UTC 28 Nov, with 53 downloads. sysnote fetched the manifest and only the first 12 MB of the GGUF (header/metadata, no weights). tokenizer.chat_template was 4,116 characters: official Qwen3 template plus the "What is" branch just before the assistant turn. Manifest had no template layer of its own, only the GGUF and a parameters file (num_ctx 16384, temperature 0.6). sysnote's reading is that a model without a Go template/renderer/parser runs on llama.cpp with Jinja enabled, so the embedded GGUF template formats the conversation. sysnote did not run the model to confirm it fires.
- This run (29 Nov) still saw the Ollama library page live. No new download count was visible in the fetched page text. This run did not fetch the registry blob or run the model.

## Detection notes (Malspark)
- Report table: live Mir2k files got "No alert" from antivirus and pickle scanners, and "Loads normally" from GGUF parsers; after gguf-radar, everything after the last tensor is removed.
- Antivirus engines and checks that only look at the last few kilobytes of a file do not see the compressed payload.
- gguf-radar (Python, MIT, github.com/Root0ne/gguf-radar) detects templates and hidden bytes without running anything, and rebuilds a clean GGUF with weights unchanged.
- Quicker general check (sysnote): template is plain text in the GGUF header; Hugging Face metadata viewer shows it; the gguf Python package from llama.cpp can read tokenizer.chat_template without loading weights.

## Boundaries / do not overclaim
- 2,428 and 2,807 are download counts, not infected machines or unique people. Report title says "2400+ Victims"; body is more careful.
- Do not write that the Ollama copy has been confirmed to fire; sysnote explicitly did not run it. Listing context 40K vs manifest num_ctx 16384 should not be collapsed into one number.
- Second-stage script for timdedid unknown.
- Mir2k downloads before 26 Nov have payload but not the armed template.
- "No alert" is from the report's test table on live Mir2k files, not a claim that no AV will ever see it.
- Do not paste PowerShell, C2 URLs, exact unpack byte lengths, or implant persistence steps in the post or card.

## Related X posts (engagement)
- Quote candidate (author): https://x.com/Root0ne/status/2126371249936806219
- https://x.com/loktar00/status/2126489284735819986 (2,589 likes, 2,263 bookmarks, 412,408 impressions at retrieval)
- https://x.com/jedisct1/status/2126675442643951803 (42 likes, 5,948 impressions)
- https://x.com/attrc/status/2126829520397435311 (quotes loktar00; ModelShield / 120 malicious models, Linux-supporting; 36 likes, 2,680 impressions)
- https://x.com/blackorbird/status/2126688809836487043 (16 likes, 1,946 impressions)
