# Autoissue configuration examples

Start with [basic.config.json](basic.config.json). Copy it to `autoissue.config.json` at the project root and set the repository, absolute checkout path and base branch.

**Review permissions before running.** The [schema](../lib/types.ts) defaults `agent.yolo` to `true`. Set it to `false` to keep agent permission checks. Use pull request mode and review the selected issues first.

| File | Scope |
| --- | --- |
| [Basic](basic.config.json) | One project with default execution settings. Agents use Codex first, then Claude Code. |
| [Advanced](advanced.config.json) | Five tasks in parallel, 45 minutes each, draft pull requests to `develop` and additional integration settings. Review the dashboard and placeholder values before use. |
| [Multiple repositories](multi-repo.config.json) | An unimplemented proposal. Use one configuration per repository. |

See the [agent guide](../docs/AGENT_GUIDE.md) for configuration and limits. Only `plan` supports `--dry-run`. It can still contact an agent to generate the plan.
