# Scope

> Status: draft. Statuses used in these docs (Decided, Proposed, Open) are defined in [decisions.md](./decisions.md).

## Goal

Give developers a basic, offline way to **compile** Azure DevOps YAML pipelines and their templates, **validate** that they compile, and **unit test** the result.

The primary goal is compile-and-validate. The test framework is deliberately small and sits on top of it.

## The boundary

Azure DevOps processes a pipeline in two phases:

1. **Compile time** (also called template expansion): templates are included, parameters are bound, and `${{ }}` expressions are evaluated. The output is one fully expanded pipeline.
2. **Runtime**: the expanded pipeline is scheduled and executed. Conditions, runtime variables and resource authorization are evaluated here.

This project covers phase 1 only. If something can be decided from the YAML files and the inputs alone, it is in scope. If it needs a server, an agent or a running job, it is out of scope.

## In scope

| Area | What it covers |
| --- | --- |
| Compilation | Parse YAML, evaluate `${{ }}` template expressions, expand `template:` and `extends:` references, and produce the expanded pipeline plus diagnostics. |
| Entry points | A whole pipeline, or a variables, stages, jobs, or steps template compiled on its own. Its structure is recognized from the YAML. |
| Validation | Report whether the entry point compiles. Missing required input is an error. See [validator/README.md](./validator/README.md). |
| Compile-time inputs | Parameters, and any variable available at compile time. Predefined variables such as `Build.Reason` are supplied by the test. |
| External templates | Templates from other repositories, read from local disk. See [external-templates.md](./external-templates.md). |
| Assertions | Which stages, jobs and steps exist; how many; dependencies between stages and between jobs; whether a property or expanded variable exists, equals a value or contains a string. See [unit-testing/README.md](./unit-testing/README.md). |
| Offline use | Compiling and testing never need network access. |

## Out of scope

| Area | Examples |
| --- | --- |
| Runtime evaluation | Evaluating `condition:`, `$(var)` macros, `$[ ]` runtime expressions, output variables, job or stage status. |
| Protected resources | Authorization of service connections, environments, agent pools, secure files and variable groups; approvals and checks. |
| Execution | Running agents, tasks or scripts. |
| Trigger behavior | Deciding whether a trigger, schedule or path filter would start a run. |
| Task validation | Checking that a task exists or that its inputs are valid. |
| Server-side processing | Pipeline decorators, required-template checks, and organization or project settings. |
| Version profiles | Emulating several Azure DevOps versions. The tool targets one version, as compatibly as possible. |

Out-of-scope content is never an error. It is kept in the expanded pipeline as literal text, so a test can still assert on that text (for example, that a `condition:` contains a given string).

## What "valid" means

A pipeline or template is **valid** when this tool can compile it. A pass does not promise that Azure DevOps will accept or successfully run the pipeline, because runtime and server-side checks are out of scope.

## Constraints

- **No runtime dependencies.** The tool ships as a single static binary or a `.wasm` file. It must not need .NET, Node.js or any service to run. Third-party Rust crates compiled into the binary are acceptable.
- **Works offline.** It must run on a local machine or in a restricted environment with no internet access.
- **Official Azure DevOps APIs only, and only optionally.** They are the one external dependency that may be considered, and no core feature may require them.
- **Reusable core.** The compiler is a library that several front ends can share (CLI, VS Code extension, others). See [architecture.md](./architecture.md).
