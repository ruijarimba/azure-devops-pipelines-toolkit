# Documentation

> The project is in a design phase. These documents are drafts and there is no implementation yet.

## Component guides

| Component | Use it to |
| --- | --- |
| [Compiler](./compiler/README.md) | Expand templates for a specific set of parameters and variables. |
| [Validator](./validator/README.md) | Interpret compilation errors and warnings without writing a test. |
| [Unit testing framework](./unit-testing/README.md) | Check the expanded structure against your expectations. |
| [Command-line interface](./cli/README.md) | Use the planned offline executable to expand, validate, or test local files. |

## Project reference

| Document | Read it to learn |
| --- | --- |
| [scope.md](./scope.md) | What the project does and does not do. Start here. |
| [architecture.md](./architecture.md) | Components, design requirements, repository layout, feasibility and risks. |
| [Test-file specification](./unit-testing/test-file.md) | Proposed user-facing YAML, input rules, result shape, and review gates. |
| [Assertion specification](./unit-testing/assertions.md) | Proposed assertion catalog, selection, comparison, and failure semantics. |
| [Unit testing examples](./unit-testing/examples.md) | Complete proposed tests for pipelines and standalone templates. |
| [Local platform reference](./reference/README.md) | Find checked Microsoft documentation summaries locally and identify remaining research gaps. |
| [Expression reference notes](./reference/expressions.md) | Syntax, function families, conversions, and ambiguities requiring conformance cases. |
| [Variable reference notes](./reference/variables.md) | Binding, representative predefined-variable availability, and context-policy gaps. |
| [Template reference notes](./reference/templates.md) | Parameter binding, insertion, iteration, and unresolved expansion behavior. |
| [Pipeline schema inventory](./validator/schema.md) | Schema sources, compile-time coverage needs, discrepancies, and proposed extraction priorities. |
| [external-templates.md](./external-templates.md) | How templates from other repositories are made available. |
| [conformance.md](./conformance.md) | How behavior is kept in line with Azure DevOps, and which facts were verified. |
| [security.md](./security.md) | What is untrusted, the threats that follow, and the behavior required. |
| [engineering-standards.md](./engineering-standards.md) | Which published guidance the rules follow, and how they are enforced. |
| [roadmap.md](./roadmap.md) | Phases, effort estimates and other uses for the compiler. |
| [decisions.md](./decisions.md) | What is Decided, Proposed and Open. The source of truth for status. |
| [glossary.md](./glossary.md) | Terms used across the docs. |

## Conventions

- **One home per fact.** Each topic is explained in one document; others link to it.
- **Status is explicit.** [decisions.md](./decisions.md) says whether something is Decided, Proposed or Open. A document that describes a proposal says so at the top.
- **Sketches are labeled.** Example syntax marked "illustrative" is not a specification.
- **Platform claims are sourced.** [conformance.md](./conformance.md) lists which statements about Azure DevOps were verified and where.

Rules for changing these documents are in [AGENTS.md](../AGENTS.md) and [CONTRIBUTING.md](../CONTRIBUTING.md). Writing rules are in [documentation.instructions.md](../.github/instructions/documentation.instructions.md).
