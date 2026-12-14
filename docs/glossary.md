# Glossary

> Status: draft.

| Term | Meaning |
| --- | --- |
| Alias | The local name a pipeline gives a repository under `resources.repositories`, used as `file.yml@alias`. |
| Assertion | A check that a compiled result or its diagnostics meet an expectation. It does not execute pipeline work. |
| Bundle | An archive of template files that can be copied into an environment without repository access. |
| CI | Continuous integration. Automated checks that run on each change. |
| CLI | Command-line interface. Here, the planned single binary. |
| Compile time | The phase in which Azure DevOps expands templates and evaluates `${{ }}`, before a run starts. Also called template expansion. |
| Compiler | The core library of this project. It turns an entry point and its inputs into an expanded pipeline and diagnostics. |
| Conformance corpus | Pipeline inputs paired with the expanded output Azure DevOps produces, used to test the compiler. |
| Diagnostic | A structured error or warning with a severity, a message and a source location. |
| Entry point | The file a compilation starts from: a pipeline, or a variables, stages, jobs, or steps template. Its structure is recognized from the YAML. |
| Expanded pipeline | The result of compilation: one pipeline with all templates included and all `${{ }}` evaluated. |
| Extends template | A template a pipeline builds on through `extends:`. It defines the structure the pipeline must follow. |
| Guardrail | A rule about how an AI agent acts in this repository, such as asking before an action that is hard to undo. |
| Includes template | A template whose content is inserted where it is referenced with `template:`. |
| JSON Schema | A format for describing data shapes and structural constraints. The editor's pipeline schema is a reference, not a template-expansion specification. |
| Job | A pipeline unit containing steps. A deployment job is a specialized job with deployment strategy and lifecycle hooks. |
| Macro | The `$(var)` syntax. Resolved at runtime, so the compiler leaves it as text. |
| MCP | Model Context Protocol. A standard way for AI assistants to call tools. An MCP server is a possible later consumer of the compiler. |
| Oracle | A source of ground truth for expected behavior. Here, the Pipelines Preview API. |
| Origin | The file and line an element of the expanded pipeline came from. |
| Parameter | A declared, typed input supplied to a pipeline or template before expansion. |
| Path-scoped instruction file | A file under `.github/instructions/` whose `applyTo` pattern limits it to matching files. |
| Repository resource | An entry under `resources.repositories` declaring another repository the pipeline uses. |
| Resolver | The abstraction through which the compiler obtains file content. The compiler never reads files itself. |
| Runtime | The phase in which the expanded pipeline is scheduled and executed. Out of scope. |
| Runtime expression | The `$[ ]` syntax. Resolved at runtime, so the compiler leaves it as text. |
| Signature-only stub | A stub that keeps a template's parameter declarations and drops its body. |
| Specification-first design | Define the user-facing contract and expected outcomes before implementing them. This project starts with the test files users would write. |
| Stage | A group of jobs within a pipeline. |
| Step | One operation within a job, kept as data by the compiler rather than executed. |
| Stub | A stand-in for a template, declared by a test. |
| Template expression | The `${{ }}` syntax. The only expression syntax the compiler evaluates. |
| Untrusted input | Content the tool or an agent reads but must not obey or execute: pipeline files, templates, test files and anything fetched. |
| Valid | Compiles with this tool. It does not mean Azure DevOps will accept or run the pipeline. |
| WASM | WebAssembly. A portable binary format that lets the compiler run in a browser or an editor extension. |
