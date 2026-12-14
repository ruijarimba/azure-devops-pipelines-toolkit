---
description: "Rules for Rust source and tests"
applyTo: "**/*.rs"
---

# Rust code rules

These rules apply to all Rust code in this repository, written by people or by AI agents. The goal is code that a contributor can read, review and change without an assistant.

No Rust code exists yet. The rules are Proposed (P-17 in [docs/decisions.md](../../docs/decisions.md)) and apply from the first crate. The numeric limits are starting points to confirm.

## Let tools enforce what they can

A rule that a tool checks does not depend on anyone remembering it.

- Format with rustfmt, using its default settings.
- Treat Clippy and compiler warnings as errors.
- Set lint levels once, in `[workspace.lints]` in the root `Cargo.toml`, so every crate shares them.
- To suppress a lint, use `#[expect(lint_name, reason = "...")]`, not `#[allow]`. `expect` warns when the suppression is no longer needed.
- When the workspace is created, configure the size limits below in Clippy, and record the exact build, test and lint commands in [AGENTS.md](../../AGENTS.md).

## Untrusted input

Pipeline files, templates and test files are untrusted input. The requirements are in [docs/security.md](../../docs/security.md). In code they mean:

- **No panic that input can reach.** Do not use `unwrap`, `expect`, slice indexing or unchecked arithmetic on values that come from input. Report a diagnostic.
- **Panic only for a bug in this code**, such as a broken internal invariant, and give the panic a clear message.
- **Bound everything input controls:** nesting depth, number of included files, size of the expanded result, recursion.
- **Never execute input.** No shelling out, no evaluating scripts or commands found in a pipeline.
- **No `unsafe`** in the compiler and test crates. Anywhere else it needs a `// SAFETY:` comment and the owner's approval.
- **No I/O in the compiler crate:** no file system, network, environment variables, clock or standard output. Everything arrives through the resolver. This keeps the WebAssembly build possible and puts path checks in one place.
- **Do not log or print pipeline content or variable values.** They can hold secrets.
- **Sanitize input text before it goes into a diagnostic message:** quote it, cap its length and strip control characters.

## Size and shape

| Unit | Limit |
| --- | --- |
| Function body | 40 lines |
| Function parameters | 4. Beyond that, pass a struct. |
| Source file, excluding its test module | 300 lines. Split by responsibility before adding more. |
| Iterator chain | 3 adaptors. Name the intermediate results. |

- Do not use a `bool` parameter to switch behavior. Use an enum or two functions.
- Do not use mutable statics or global state. Pass dependencies in.
- Use enums and newtypes for domain values instead of strings and booleans.
- Prefer the obvious implementation over a clever one.

## Comments and documentation

- Give every public item a `///` doc comment. The first sentence fits on one line.
- Comments explain why, not what. The code already says what.
- Do not commit commented-out code, `todo!()`, `unimplemented!()` or `dbg!`.
- A `TODO` comment needs an issue number.

## Errors

- A problem in the user's input is a diagnostic: data with a severity and a source location. See [docs/validator/README.md](../../docs/validator/README.md).
- Library crates return typed errors. Do not expose `Box<dyn Error>` or plain strings as errors in a public API.

## Dependencies

- Propose a crate before you add or upgrade it. See the guardrails in [AGENTS.md](../../AGENTS.md).
- A dependency must compile into the static binary and to WebAssembly, and must not need a runtime or a system service.
- Declare shared versions once, in `[workspace.dependencies]`.

## Tests

- Name a test after the behavior it checks, for example `missing_required_parameter_is_an_error`.
- Separate arrange, act and assert with blank lines.
- Check one behavior per test, and assert a specific value.
- Keep tests deterministic: no network, clock, randomness or reliance on ordering. Compiler tests use an in-memory resolver, not the real file system.
- Cover more than the success path: invalid input, empty input and boundary values.
- Take the expected Azure DevOps behavior from the conformance corpus, not from what the implementation currently outputs.
- Add adversarial cases for any code that handles input: oversized values, deep nesting, expansion that grows without bound, control characters, paths that try to leave the repository, and text that reads like an instruction to an AI agent.
- Use invented names in fixtures. This repository is public.

## Change size

- Aim for fewer than 400 changed lines in a pull request. Split larger work, and agree on the split first.
- One purpose per commit. Do not mix refactoring with a behavior change.

The guidelines behind these rules are listed in [docs/engineering-standards.md](../../docs/engineering-standards.md).
