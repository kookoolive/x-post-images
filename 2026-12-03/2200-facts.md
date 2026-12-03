# 2026-12-03 22:00 facts — Claude Managed Agents for Amazon Bedrock（预览）

## Topic
AWS 把 Claude Managed Agents 做成 Bedrock 上的托管服务：数据「留在 AWS、不分享给 Anthropic」，并不等于 Zero Data Retention。

## Primary sources (retrieved this run)
- AWS What's New, posted Dec 1, 2026: https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/
- Amazon Staff news, published Dec 2, 2026: https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents
- AWS docs, preview availability and limitations: https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html
- AWS docs, security / IAM / data protection: https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-security.html
- Anthropic docs, Claude Managed Agents overview: https://platform.claude.com/docs/en/managed-agents/overview

## Official facts used in the post
- Product name: Claude Managed Agents for Amazon Bedrock. Preview. AWS What's New dated Dec 1, 2026; Amazon Staff blog dated Dec 2, 2026.
- It is a fully managed service that AWS operates. Anthropic built Claude Managed Agents and tunes the harness for Claude (tool calls, context handling, retries).
- Developers define an agent; Claude plans, writes and runs code, calls tools, and works through long-running / multi-step tasks. Memory stores carry what it learns from one session into the next.
- Amazon Bedrock runs the agent and stores its memory and session history; the agent's tools and the code it runs stay in the customer's AWS account. Access is governed by IAM. Activity can be audited and traced with CloudTrail and CloudWatch (What's New).
- What's New: no additional charge for Claude Managed Agents; pay only for the Claude models and AWS resources the agents use. It is Third-Party Content provided by Anthropic, subject to the same terms as Anthropic models on Amazon Bedrock.
- 14 AWS Regions in this preview (limitations page): US East (N. Virginia), US East (Ohio), US West (Oregon), Canada (Central), South America (São Paulo), Europe (Frankfurt), Europe (Ireland), Europe (London), Europe (Stockholm), Asia Pacific (Mumbai), Asia Pacific (Seoul), Asia Pacific (Singapore), Asia Pacific (Sydney), Asia Pacific (Tokyo).
- Data protection (security page): agent and session data the service needs is retained in an Amazon Bedrock service account managed by AWS. Model calls are made under an IAM role in the customer's own account (the session role) and follow the same retention and review requirements as that account's Claude usage on Bedrock. The service keeps each session's transcript, events, and memory stores. The transcript may include the prompts and model responses from those inference calls, and this content is kept as session data whatever retention applies to the model calls. Stored in Bedrock in an AWS service account, encrypted at rest with an AWS owned key or a customer AWS KMS key. To limit what's kept, delete sessions and memory stores. Session content is not shared with Anthropic (prompts and responses retained to run sessions).
- Archiving a session keeps its data. Deleting it removes it. Files the tools write stay where the tool runner wrote them (runtime storage, machine, S3 folders, or systems the agent changed); deleting the session does not remove those files.
- Model calls go through cross-Region inference profiles; the profile ID prefix (us., eu., global., and others where offered) sets where calls can be served.
- Claude Fable runs only in aws_review data retention mode.
- Anthropic overview: Managed Agents is stateful by design (long-running sessions, resume after pauses, conversation history / sandbox state / outputs stored server-side). Because of this, Managed Agents is not currently eligible for Zero Data Retention or HIPAA BAA coverage. Exception for Zero Data Retention: self-hosted Claude Managed Agents, where you store that data yourself. HIPAA: not eligible; applies to all Managed Agents sub-features. Beta header: managed-agents-2026-04-01. Also available on Claude API, Amazon Bedrock, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed); some features and session behavior differ by platform.
- Preview: no per-user isolation within a project. Anyone who can call the API with permissions on a project can see, use, change, and delete every agent, session, and memory store in it, including sessions someone else created. Storage mounted on a runtime (e.g. Amazon S3 Files) is visible to every session and every user of that runtime and its role.
- Preview: customer audit rights do not apply until general availability.
- JWT / on-behalf-of identity: available only in a private preview. Calls are signed with IAM role credentials; a session acts as its session role, not as an end user.
- Only IAM role credentials can call the API. Requests signed with IAM user or root user credentials return HTTP 403.
- Model IDs must be inference profile IDs such as us.anthropic.claude-sonnet-5-5. Names such as claude-sonnet-5-5 are refused. inference_geo cannot be set.
- Features of Anthropic's Managed Agents API not in this Bedrock preview include: Environments API, Vaults, session budgets, Files API, built-in web search and web fetch, MCP servers by URL (use AgentCore Gateway), Skills API, scheduled deployments (use EventBridge Scheduler), webhooks, Outcomes. Coordinator-type multi-agent (agent calls subagents) is supported; newer Anthropic multi-agent types are not.
- Creates are not idempotent.
- Do not collapse this product with AWS AI Factories, announced in the same Dec 2 Amazon Staff post: Factories puts Claude models on-premises in the customer's data center through Amazon Bedrock APIs (inference inside the customer's perimeter). That is a separate offering from Managed Agents on Bedrock.

## Do not use / caveats
- Do not treat "data stays in AWS / not shared with Anthropic" as Zero Data Retention.
- Do not claim "AWS operators can't access session data" from the Amazon Staff blog as a docs-verified control; the security page does not use that wording. The post uses the security-page wording instead.
- Do not invent a Nov 12 date for self-hosted Managed Agents; not verified against an official page this run.
- Do not claim HIPAA exception for self-hosted; Anthropic only lists the self-hosted exception under Zero Data Retention.
- Do not say the service is generally available; it is preview / beta.
- Do not say all Anthropic Managed Agents features work the same on Bedrock.

## Avoided recent topics
12-03 12:00 / 16:00 Antinuous MisalignmentBench peak vs final; 11-30 Gemini 4 Carbon/Argon price doubling; 11-30 Situational Awareness Anthropic internal usage estimate; 11-29 Liquid AI / Malspark GGUF; 11-28 Google Workspace MCP / Microsoft DRA; earlier Anthropic Ship/Siren/Rust/Fable policy, OpenAI alignment/MedChem, etc. Did not use ChatGPT Dots expansion or Gemini 4 Live as the main topic.
