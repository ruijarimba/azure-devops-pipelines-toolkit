# Security

> Status: draft. The requirements below are Proposed (P-16 in [decisions.md](./decisions.md)). Nothing is implemented yet.

This document lists what the toolkit must treat as untrusted, the threats that follow, and the behavior required of the compiler and its consumers. It is for anyone designing or reviewing code in this repository.

## Why it matters

The toolkit reads YAML that its user did not necessarily write: templates from other teams, other repositories and other organizations. Its output is read by terminals, editors and AI agents. Both directions need care.

## Untrusted input

| Input | Why it is untrusted |
| --- | --- |
| Pipeline and template files | May come from any repository, including ones the user does not control. |
| Test files | Live next to the pipelines and are written by the same authors. |
| Repository mapping configuration | Decides which folders the tool reads. |
| Template bundles | Produced by someone else and copied in. |

## Threats and requirements

| Threat | Requirement |
| --- | --- |
| Running code from a pipeline | The tool never runs a script, task or command found in its input. It reads YAML and nothing else. This follows from the compile-time scope. |
| Reading files outside the mapped folders | The resolver confines every template path to the root of the repository it belongs to. A path that leaves that root, through `..`, an absolute path or a symbolic link, is an error. |
| Resource exhaustion | Limits apply to the number of files, nesting depth and size of the expanded result. Include cycles are detected. Azure DevOps has limits of its own (see [compiler/README.md](./compiler/README.md)); the exact values here are Q-10. |
| Leaking sensitive values | The tool needs no credentials and sends nothing anywhere: no network access and no telemetry. It does not log pipeline content or variable values. |
| Injection through output | Text taken from input and placed in a diagnostic message is quoted, capped in length and stripped of control characters. The location is given as structured fields, not embedded in the message. The terminal front end removes control sequences before printing. |
| Manipulating an AI agent | The expanded pipeline and all diagnostics are data. A consumer that passes them to a model, such as a Model Context Protocol (MCP) server, must present them as untrusted content and never as instructions. |
| Compromised dependency | Few dependencies, each proposed and reviewed before it is added. The lockfile is committed. Advisory and license checks run in continuous integration once it exists (Q-14). |

Whether Azure DevOps itself rejects a template path that leaves the repository root has not been verified. The requirement above holds either way, because it protects the machine the tool runs on.

## Not in the threat model

- The pipeline's own security at runtime, such as secrets handling or protected resources. That is out of scope; see [scope.md](./scope.md).
- A user who has write access to the machine the tool runs on.

## Reporting a vulnerability

No reporting channel is set up yet. That is part of Q-15 in [decisions.md](./decisions.md).

## Where the rules are applied

- Coding rules that follow from this document: [rust.instructions.md](../.github/instructions/rust.instructions.md).
- How AI agents working in this repository treat untrusted content: [AGENTS.md](../AGENTS.md).
- The published guidance behind this document: [engineering-standards.md](./engineering-standards.md).
