# Decisions and open questions

> Status: living document. Update it whenever a decision is made, changed or questioned.

## Statuses

| Status | Meaning |
| --- | --- |
| **Decided** | Stated by the project owner. Do not change without the owner's agreement. |
| **Proposed** | A recommendation that has not been explicitly confirmed. It may be challenged, and should be confirmed before code depends on it. |
| **Open** | Not yet answered. |

Only the project owner moves an item to Decided.

## Decided

| ID | Decision | Detail |
| --- | --- | --- |
| D-01 | Compile-time features only | [scope.md](./scope.md) |
| D-02 | Runtime and server-side behavior is out of scope | Conditions, runtime variables, job status, authorization of protected resources. [scope.md](./scope.md) |
| D-03 | External templates are read from local disk | [external-templates.md](./external-templates.md) |
| D-04 | The core is a reusable Rust library that also compiles to WASM | Intended consumers include a standalone CLI and a VS Code extension. [architecture.md](./architecture.md) |
| D-05 | No runtime dependencies | A single static binary or `.wasm` file. No .NET, Node.js or services. |
| D-06 | Must run offline | Local machines and restricted environments with no or very limited internet access. |
| D-07 | Official Azure DevOps APIs are the only external dependency that may be considered | Optional. No core feature may need them. |
| D-08 | Compile-time variables are supplied by the test | Includes predefined variables such as `Build.Reason`. |
| D-09 | An unsupplied compile-time variable evaluates to empty and raises a warning | Not an error. [validator/README.md](./validator/README.md) |
| D-10 | Missing required input is an error | For example a required parameter with no value. |
| D-11 | Test syntax stays as close as possible to pipeline YAML | Developers should not have to learn a new language. Helm-style tests were rejected. [unit-testing/README.md](./unit-testing/README.md) |
| D-12 | The main goal is to compile and validate | Tests can target a whole pipeline or a template. Standalone variables templates are also supported by D-22. |
| D-13 | Assertions stay minimal | Existence, counts, dependencies, property exists, equals or contains. No task validation. |
| D-14 | No version profiles | One target version, as compatible as possible. |
| D-15 | "Valid" means the tool can compile it | [scope.md](./scope.md) |
| D-16 | The repository is named `azure-devops-pipelines-toolkit` | Names of crates, packages and the CLI binary are open. |
| D-17 | The repository serves humans and AI agents alike | Documentation is a first-class deliverable. [AGENTS.md](../AGENTS.md) |
| D-18 | Source code and agent instruction files follow published best practice from major vendors, such as Google, Microsoft and Anthropic | Covers security, guardrails and maintainability. [engineering-standards.md](./engineering-standards.md) |
| D-19 | Use American spelling throughout the repository | Preserve exact external names and identifiers. |
| D-20 | Design the testing framework specification-first, starting with what users write | Explain it for beginners and begin the [unit testing guide](./unit-testing/README.md) with a Hello, world example. No implementation yet. |
| D-21 | Recognize the target structure from YAML; do not require `kind` in tests | Preserve the expanded root in assertions, including identical shorthand-pipeline and template forms. [Compiler](./compiler/README.md#entry-point-recognition). |
| D-22 | Variables templates can be standalone test targets | Their expanded values are available under `result.variables`. Resolves Q-06. |

The repository is currently documentation-only by the owner's instruction. That is a phase, not a design decision; it is tracked in [AGENTS.md](../AGENTS.md) and [roadmap.md](./roadmap.md).

## Proposed

| ID | Proposal | Detail |
| --- | --- | --- |
| P-01 | `$(var)` and `$[ ]` are kept as literal text with no diagnostic | Follows from D-02. [compiler/README.md](./compiler/README.md) |
| P-02 | One repository with a Cargo workspace | [architecture.md](./architecture.md) |
| P-03 | The compiler is a separate library from the test layer, with a JSON-serializable output model | [architecture.md](./architecture.md) |
| P-04 | Every output element records its origin (file and line) | [architecture.md](./architecture.md) |
| P-05 | Diagnostics are structured data with two severities, plus a strict option | [validator/README.md](./validator/README.md) |
| P-06 | The compiler core does no file or network access; a resolver supplies files | [architecture.md](./architecture.md) |
| P-07 | Directory mapping and stubs are the first template sources; bundles and fetching come later | [external-templates.md](./external-templates.md) |
| P-08 | Repositories are identified by type and name, not by alias | [external-templates.md](./external-templates.md) |
| P-09 | An unavailable external template is an error unless stubbed | [external-templates.md](./external-templates.md) |
| P-10 | A conformance corpus, captured with the Preview API, is built before the compiler | [conformance.md](./conformance.md) |
| P-11 | Expected structure is written as a partial pipeline; counts and negatives use pipeline expression functions | [unit-testing/README.md](./unit-testing/README.md) |
| P-12 | Third-party Rust crates may be compiled in, including a YAML parser | The owner accepted "a single static binary"; the choice of crates has not been discussed. |
| P-13 | Normalize default `dependsOn` within the preserved root | [compiler/README.md](./compiler/README.md). The earlier implicit-wrapper proposal is superseded by D-21. |
| P-14 | `AGENTS.md` holds the instructions for every task; rules for one file type live in path-scoped files under `.github/instructions/` | [engineering-standards.md](./engineering-standards.md) |
| P-16 | Security requirements: no execution of input, path confinement, resource limits, sanitized diagnostics, no telemetry | [security.md](./security.md) |
| P-17 | Rust code rules, including size limits and no panics on input | [rust.instructions.md](../.github/instructions/rust.instructions.md) |
| P-18 | Consumer-first test-file contract with YAML-based entry-point recognition and isolated cases | [test-file.md](./unit-testing/test-file.md). No test-generation expansion in the initial draft. |
| P-19 | Unique partial structural matching plus expression assertions and three test-only helpers | [assertions.md](./unit-testing/assertions.md). No silent first-match selection. |
| P-20 | Compilation outcome and exact diagnostic-code occurrence checks | [test-file.md](./unit-testing/test-file.md) and [diagnostic codes](./unit-testing/assertions.md#compilation-and-diagnostic-checks). |
| P-21 | Normalize literal stage/job dependencies to sequences without changing the root | [test-file.md](./unit-testing/test-file.md#the-result-available-to-assertions). Root preservation is Decided in D-21; dependency normalization remains Proposed. |

## Open

| ID | Question |
| --- | --- |
| Q-01 | Which Azure DevOps version is the target, and how is it named? |
| Q-02 | Approve or revise the proposed [test-file contract](./unit-testing/test-file.md), including naming and explicit file selection. |
| Q-03 | Approve or revise the proposed [matching rules](./unit-testing/assertions.md), including ambiguous and unnamed steps. |
| Q-04 | Approve or revise the proposed [compilation expectations](./unit-testing/test-file.md#compilation-expectations) and diagnostic-code contract. |
| Q-05 | How stubs are declared, and the format of signature-only stubs. |
| Q-06 | Resolved by D-22: variables templates can be test entry points. |
| Q-07 | Configuration file for repository mappings: name, format and location. |
| Q-08 | Names for the crates, the npm package and the CLI binary. On 2026-11-30 `azure-devops-pipelines-toolkit` and `azure-pipelines-toolkit` were both unregistered on crates.io and npm. |
| Q-09 | How deep structural validation goes, and whether it uses Microsoft's JSON schema. See the [schema inventory](./validator/schema.md) for sources, coverage, and limitations. |
| Q-10 | Should the tool enforce Azure DevOps limits (100 files, 100 nesting levels)? |
| Q-11 | Should a compile-time `if` that compares a value containing `$( )` raise a warning? |
| Q-12 | Where the conformance corpus lives, and how entries are sanitized. |
| Q-13 | Which YAML parser crate, and the policy for adding dependencies. |
| Q-14 | Build and release practice: minimum Rust version, CI, versioning, publishing, lint levels, test coverage target, and dependency audit tooling. |
| Q-15 | Which enforcement controls to turn on: branch protection, `CODEOWNERS`, private vulnerability reporting with a `SECURITY.md`, and shared agent client settings. See [engineering-standards.md](./engineering-standards.md). |

## Change log

| Date | Change |
| --- | --- |
| 2026-11-30 | Initial draft from the first design discussion. |
| 2026-11-30 | Added D-18, P-14 to P-17 and Q-15 after reviewing the agent files of the MCP server repository. |
| 2026-11-30 | Confirmed P-15 as D-19: American spelling applies throughout the repository. |
| 2026-11-30 | Added P-18 through P-21 as consumer-first testing drafts. Q-02 through Q-04 remain open pending approval. |
| 2026-11-30 | Recorded the owner's specification-first workflow and beginner-friendly documentation requirement as D-20. |
| 2026-11-30 | Removed explicit test `kind` fields following the owner's correction. Recorded YAML-based recognition, root preservation, and standalone variables-template testing as D-21 and D-22; revised P-13, P-18, and P-21. |
