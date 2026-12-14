# Engineering standards

> Status: draft. The requirement to follow published best practice is Decided (D-18 in [decisions.md](./decisions.md)). How it is applied is Proposed.

This document records which published guidance the rules in this repository follow, where each is applied, and how the rules are enforced. Read it before you change a rule, so that the reason for the rule is not lost.

## Sources

The table says how far each source was checked on 2026-11-30. "Read" means the relevant sections were read that day. "Link checked" means only that the page exists; what is taken from it rests on prior knowledge.

| Area | Source | What this repository takes from it | Applied in |
| --- | --- | --- | --- |
| Agent instruction files | [GitHub Copilot repository custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) (read) | Three kinds of file: repository-wide, path-specific with `applyTo`, and `AGENTS.md`. Instructions are short and not specific to one task. | [AGENTS.md](../AGENTS.md), `.github/instructions/` |
| Agent instruction files | [Claude Code memory](https://code.claude.com/docs/en/memory) and [best practices](https://code.claude.com/docs/en/best-practices) (read) | Under 200 lines per always-loaded file. Concrete, checkable instructions. No contradictions between files. Plain wording instead of capitals and "IMPORTANT". Instruction files are context, not enforcement. | [AGENTS.md](../AGENTS.md), [CLAUDE.md](../CLAUDE.md) |
| Agent instruction files | [AGENTS.md format](https://agents.md/) (read) | One predictable file that many agents read. | [AGENTS.md](../AGENTS.md) |
| Agent guardrails | [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (read) | Confirm before actions that are destructive, hard to reverse or visible to others. Do not bypass checks to get past an obstacle. Give the reason for a rule. | [AGENTS.md](../AGENTS.md) |
| Agent guardrails, product security | [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/) (link checked) | Prompt injection, excessive agency and unsafe handling of output as named risks. | [AGENTS.md](../AGENTS.md), [security.md](./security.md) |
| Product security | [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) (link checked) | Least privilege and treating tool output as untrusted. | [security.md](./security.md) |
| Documentation | [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/), [Google developer documentation style guide](https://developers.google.com/style), [Digital.gov plain language guide](https://digital.gov/guides/plain-language) (links checked) | Plain words, short sentences, active voice, American spelling, sentence-case headings. | [documentation.instructions.md](../.github/instructions/documentation.instructions.md) |
| Rust code | [Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/) from Microsoft (checklist read, detail pages not) | Static verification, `#[expect]` for lint overrides, avoiding `unsafe` and statics, panics reserved for bugs, shared workspace settings. | [rust.instructions.md](../.github/instructions/rust.instructions.md) |
| Rust code | [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) (link checked) | Public API conventions. | [rust.instructions.md](../.github/instructions/rust.instructions.md) |
| Change size | [Google engineering practices: small changes](https://google.github.io/eng-practices/review/developer/small-cls.html) (link checked) | Small, single-purpose changes are easier to review. | [rust.instructions.md](../.github/instructions/rust.instructions.md) |

## Reused from the MCP server repository

Several rules were adapted from the owner's `azure-pipelines-guidelines-ai-mcp` repository on 2026-11-30.

| Reused | Adapted how |
| --- | --- |
| Agent behavior principles | Condensed into the guardrails in [AGENTS.md](../AGENTS.md), so that every agent loads them from one place. |
| Markdown and documentation rules | Two overlapping files merged into one, with their contradictions resolved. |
| Maintainability and testing rules | Rewritten for Rust. The C#-specific rules were dropped. |
| Treating tool output as untrusted, and adversarial tests | Carried into [security.md](./security.md) and the Rust rules. |
| Recording the source of each rule | This document. |

Not reused: the Visual Studio solution rules, the C# patterns, the prompt files for adding rules and MCP tools, the automation-file rules and the session progress log. They are specific to that repository, or have nothing to apply to here yet.

The numeric size limits in the Rust rules come from that repository's limits, loosened for Rust. They do not come from a published guide.

## Structure of the instruction files

| Choice | Reason |
| --- | --- |
| [AGENTS.md](../AGENTS.md) holds everything that applies to every task | It is the one file that Copilot, Claude Code and other agents all load. |
| Rules for one file type live in `.github/instructions/` | Copilot loads them only for matching files, which keeps the always-loaded text short. [AGENTS.md](../AGENTS.md) lists them for agents that do not read `applyTo`. |
| Each rule is written once | Two copies drift apart, and an agent that sees two versions may follow either. |
| Rules state their reason | An agent can then handle a case the rule did not foresee. |
| Detailed rationale lives here, not in the instruction files | It is needed when changing a rule, not on every task. |
| Platform research starts with focused [local reference notes](./reference/README.md) | The owner requested fewer repeat documentation fetches to reduce token usage and time. Notes retain sources, checked dates, and gaps; they do not replace fresh evidence when needed. |

## Enforcement

Instruction files guide an agent. They do not stop it. A rule that must hold needs a technical control.

| Rule | Control | State on 2026-11-30 |
| --- | --- | --- |
| No secrets in the repository | GitHub secret scanning and push protection | Enabled |
| The owner approves every change | Branch protection or a ruleset on `main` | Not configured |
| The owner reviews changes to agent instruction files | A `CODEOWNERS` file, which needs the control above to have effect | Not present |
| Vulnerabilities can be reported privately | GitHub private vulnerability reporting and a `SECURITY.md` | Not enabled |
| Valid Markdown | markdownlint-cli2 with the [repository configuration](../.markdownlint-cli2.jsonc) | Local command documented in [AGENTS.md](../AGENTS.md#documentation-validation); no CI yet |
| Formatting, lints and size limits | rustfmt and Clippy in continuous integration | No code yet |
| Dependency advisories and licenses | An audit tool in continuous integration, and Dependabot | No code yet |
| An agent cannot read secret files or run destructive commands | Settings in each agent client, such as deny rules | Left to each user |

Which of these to turn on is Q-15 in [decisions.md](./decisions.md).
