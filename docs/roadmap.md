# Roadmap and reuse

> Status: draft. The order and the estimates are Proposed.

## Phases

| Phase | Content | State |
| --- | --- | --- |
| 0. Design | Scope, semantics, architecture and decisions written down. | In progress |
| 1. Conformance corpus | Small cases captured from Azure DevOps to define expected behavior. | Not started |
| 2. Compiler | Parsing, expressions, expansion, local file resolution, diagnostics. | Not started |
| 3. Tests and CLI | Test file format, assertions, a single binary. | Not started |
| 4. WASM and editor | WASM build and a VS Code extension. | Not started |
| Later | Bundles and fetching for external templates, MCP server, other consumers below. | Not started |

The corpus comes before the compiler on purpose: without it there is nothing to say whether the compiler is right.

## Effort

Order-of-magnitude guesses for one experienced developer, made before any prototyping and before the scope was narrowed to compile-and-validate:

- **First usable version:** 2 to 3 months. Common template features, local repository mapping, basic assertions, CLI.
- **High fidelity:** 6 to 12 months. Edge cases, a broad conformance suite, editor integration.
- **Ongoing:** maintenance to follow platform changes.

Treat these as rough. They have not been revisited against the narrower scope.

## Other uses for the compiler

The compiler turns files and inputs into an expanded pipeline plus diagnostics. Unit testing is the first consumer. Others that need the same thing:

| Use | What it does |
| --- | --- |
| Local preview | Print the expanded YAML offline. |
| CI and pre-commit validation | Fail a pull request when a pipeline or template no longer compiles. |
| Editor support | Inline errors, hover to see what a `${{ }}` expression evaluates to, jump to a template, preview the result. |
| Impact analysis | Compile every consuming pipeline before and after a shared-template change and diff the results. |
| Template usage map | Show which pipelines use which templates, and find unreferenced templates. |
| Policy checks | Run rules over the expanded pipeline, such as "every pipeline extends the approved template". |
| Visualization | Render the stage and job dependency graph. |
| Documentation | Generate a parameter reference for each template. This needs only the parser. |
| Security review and migration | A flattened pipeline shows what actually runs. |
| MCP server | Give AI agents an offline feedback loop: compile and validate, expand, describe a template's parameters, run tests, check impact. |

None of these is committed work. They are listed so that design choices keep them possible, which is why [architecture.md](./architecture.md) requires a separate compiler library, origin tracking and structured diagnostics.

All of them inherit the same limits as the tests: compile time only, and only as faithful as the compiler's parity with Azure DevOps.
