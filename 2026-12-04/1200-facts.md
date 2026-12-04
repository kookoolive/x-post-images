# 2026-12-04 12:00 facts

## Topic
Anthropic Terraform provider 公开测试：写成代码不等于系统提示进不了 state。

## Primary sources (retrieved this run)
- @ClaudeDevs announcement (2026-12-03 22:43:27 UTC, id 2128621163396088106): https://x.com/ClaudeDevs/status/2128621163396088106
  - Text: public beta; define Claude Managed Agents, workspaces, and members as code; version with the rest of infrastructure; review each change with terraform plan; set `anthropics/anthropic` as a provider.
  - Metrics at fetch: ~3147 likes, 1975 bookmarks, 247909 impressions, 193 reposts, 87 quotes, 101 replies. Has a 20s demo video.
- Claude Platform docs, Terraform provider: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform
- How the Terraform provider behaves: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior
- Operate the Terraform provider: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/operations
- Terraform Registry docs: https://registry.terraform.io/providers/anthropics/anthropic/latest/docs
- Terraform Registry listing: https://registry.terraform.io/providers/anthropics/anthropic/latest
  - Published: December 3, 2026; example version 0.1.0; "This week: 54" downloads at fetch time (moving number, not used in the post).

## Verified facts used in the post
- Public beta / pre-release; resource types and arguments can change; commit the lock file.
- Official source address is only `anthropics/anthropic`. A provider runs with access to Anthropic credentials; one installed from any other address could read them.
- In a module, each module that uses the provider's resources needs `source = "anthropics/anthropic"` in its own `required_providers`. Without it, Terraform searches for `hashicorp/anthropic`, and `terraform init` fails.
- Platform docs requirements: Terraform 1.11 or later; the `ant` CLI; for Managed Agents resources, an organization with access to Claude Managed Agents.
- Registry docs requirements: Terraform 1.0 or later (1.11 or later to set write-only secrets). Do not merge with the platform-docs 1.11 line.
- `organization_id` is required on the default (`platform`) Claude API provider block. Every plan verifies credentials belong to that organization and refuses otherwise. `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` override a login profile; docs tell you to `unset` them if you intend to use `ant auth login`.
- State and plan output (behavior page, "State and plan output"): Terraform stores everything you configure in plain text in its state, and plan output shows the same values, including in pull-request comments and CI logs. Marking a value as sensitive hides it from plan output, but Terraform still stores it in state.
- For Managed Agents resources, state holds agent system prompts, custom tool schemas, memory content, and skill files written as `content`. For a skill file given as `source`, state stores only its hash.
- Exceptions: vault credential secrets and a deployment's GitHub repository token are write-only arguments (`_wo`). Terraform sends a write-only value to the API but never stores it in state or plans.
- Operations page: declare variables that supply write-only arguments with `ephemeral = true`, because a saved plan records the value of every variable that isn't ephemeral. Never commit `.tfstate`; treat saved plans and CI state/plan artifacts as secrets. Use an encrypted, versioned, access-logged, access-controlled remote backend with locking.
- Registry Security: state contains the MCP server URLs of every agent that Terraform reads, including the agents that `anthropic_beta_agents` lists. Put tokens in a vault credential instead of the URL.
- Deletion protection is on by default. `terraform destroy` stops with an error until you set `deletion_protection = false` and apply that change on its own, then destroy. Platform cleanup section: this deletes the environment and archives the agent.
- Behavior destroy table (Managed Agents): `anthropic_beta_agent` archives the agent permanently, and its deployments with it; `anthropic_beta_environment` deletes the environment; vault / vault credential / skill / memory store / memory delete; `anthropic_beta_deployment` archives the deployment permanently (ends its schedule). Organization: workspace and service account are archived permanently, etc.
- Agent versions: every change to an agent publishes a new version; `version` starts at 1 and increases with each apply that changes the agent.
- Amazon Bedrock: set `platform = "bedrock"`. Only `anthropic_beta_bedrock_agent`, `anthropic_beta_bedrock_memory_store`, `anthropic_beta_bedrock_memory`, and their data sources are available there, and they aren't available on any other platform. `organization_id`, `profile`, `api_key`, `auth_token`, and `base_url` aren't available. Unset `AWS_BEARER_TOKEN_BEDROCK`.
- Separate from Bedrock: `platform = "aws"` (Claude Platform on AWS) and `platform = "google_cloud"` (Claude Models on Google Cloud, Anthropic managed). Both need `workspace_id` of an existing workspace and use cloud credentials.
- A resource can't move to another platform, cloud account, project, or region.
- Sessions aren't Terraform resources.
- This run did not execute the provider or apply any configuration.

## Intentionally not used / do not mix
- Registry "this week: 54" download count (moving).
- Yesterday's Bedrock Managed Agents session-retention / ZDR / HIPAA facts (different product surface; only mention Bedrock here as a separate Terraform `platform` with a short resource list).
- Unverified rumor posts about A/B checkpoints (Fable 5.5 etc.).
- Other identically named community providers on the Registry (frank-bee, TrogonStack, mozilla) — official docs warn about non-official source addresses in general, not these names specifically.
