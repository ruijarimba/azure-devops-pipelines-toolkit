# Conformance

> Status: draft. The approach is Proposed.

## The problem

Azure DevOps compiles pipelines on the server. There is no public specification of that compiler and no open-source reference implementation of it. This project therefore defines correct behavior by imitation, and Azure DevOps can change that behavior without notice.

This is the main risk to the project (see [architecture.md](./architecture.md)).

## Target version

The tool targets **one** Azure DevOps version and aims to be as compatible with it as possible. It does not offer version profiles. Which version that is, and how it is named, is an open question.

## Approach

Build a **conformance corpus**: pipeline inputs paired with the expanded output Azure DevOps really produces. The compiler is tested against it.

### Oracle: the Pipelines Preview API

```http
POST https://dev.azure.com/{organization}/{project}/_apis/pipelines/{pipelineId}/preview?api-version=7.1
```

With `previewRun: true` the service does not create a run. It returns the final YAML after parsing templates. The request can also carry `yamlOverride` (different YAML to preview without committing it), `templateParameters` and `variables`.

- This is a **maintainer tool** for producing and refreshing the corpus. Users of the toolkit never call it.
- It is consistent with the project constraints: it is an official Azure DevOps API, and no core feature depends on it.

### Rules for the corpus

- **Never commit real company pipelines.** This repository is public. Corpus entries must be written for the purpose or fully sanitized: no organization, project or repository names, no service connection names, no internal URLs.
- **Record provenance.** Each expected output should note when it was captured and against what.
- **Prefer small cases.** One behavior per case makes drift easy to locate.

## Behavioral references

Start with the [local platform reference](./reference/README.md) for checked summaries and research gaps. Consult the upstream sources below when the local evidence does not cover the question or needs refreshing.

| Reference | Use |
| --- | --- |
| [Template expressions](https://learn.microsoft.com/azure/devops/pipelines/process/template-expressions), [templates](https://learn.microsoft.com/azure/devops/pipelines/process/templates), [template parameters](https://learn.microsoft.com/azure/devops/pipelines/process/template-parameters) and [expressions](https://learn.microsoft.com/azure/devops/pipelines/process/expressions) on Microsoft Learn | Documented behavior. The first source to check. |
| [YAML schema reference](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema/) and the [JSON schema](https://github.com/microsoft/azure-pipelines-vscode/blob/main/service-schema.json) used by the Azure Pipelines VS Code extension | Allowed keys and shapes. |
| [Variables](https://learn.microsoft.com/azure/devops/pipelines/process/variables) on Microsoft Learn | When each expression syntax is processed, and how it renders when a variable is not found. |
| Preview API | Ground truth where the documentation is silent. |
| [Runner.Server](https://github.com/ChristopherHX/runner.server) | An unofficial local emulator for GitHub Actions and Azure Pipelines, written in C#. Evidence that local expansion is achievable, and a behavioral reference. It is **not** a dependency, and its code must not be copied without checking its license. |

## Verification status of platform facts

Agents and humans should know which statements in these docs were checked.

Checked against Microsoft Learn on 2026-11-30:

- The limits on included files, nesting depth and parsing memory.
- The parameter data types, and that `stringList` is not available in templates.
- The repository resource fields; the `name` format per `type`; the default `ref`; template expressions being allowed in `ref` but not `name`; `endpoint` for another Azure DevOps organization.
- `@self`.
- The Preview API request shape.
- The `variables` context in template expressions excluding runtime variables.
- An unknown variable in `${{ }}` rendering as an empty string, and when each of the three syntaxes is processed.
- Stages running sequentially in the order defined by default, and jobs running in parallel unless `dependsOn` is set.
- Template path resolution (relative to the including file; from the repository root with a leading `/`).
- The JSON schema for pipeline YAML being available in the `microsoft/azure-pipelines-vscode` repository.

Schema research on 2026-11-30 is recorded in the [pipeline schema inventory](./validator/schema.md), with source links:

- The Learn YAML index separates pipeline syntax from task documentation.
- The task-step reference documents common properties and identifies `task` as the required first property.
- The editor schema at revision `9e40e814abd20917f273dd587497086f0476a563` declares Draft 7, includes editor-specific keywords and task-specific alternatives, and has separate template definitions.
- That schema models boolean spellings as strings and includes `stringList` in `templateParameterType`, despite Learn excluding it from templates.
- The extension README distinguishes its generic bundled schema from organization-specific schemas.
- Expression-placement guidance differs between the general template-expression page and the repository `ref` reference. This needs target-specific conformance testing.

Additional relevant sections of Microsoft Learn were reviewed on 2026-11-30 and summarized locally:

| Local evidence | Facts checked | Not established by that review |
| --- | --- | --- |
| [Expressions](./reference/expressions.md) | Literal and access syntax, missing-lookup null, function inventory, documented comparison and short-circuit rules, and selected type conversions. | A full grammar, all function contracts, numeric edge cases, and exact Unicode behavior. |
| [Variables](./reference/variables.md) | String values, YAML scope precedence, declaration order guidance, and the listed predefined-variable template-availability flags. | Caller-input precedence, complete availability, or variable-group compile-time visibility. |
| [Templates](./reference/templates.md) | Parameter declaration guidance, insertion, flattening, iteration, escaping, and variable-template restrictions. | Complete expansion phase ordering or behavior of discarded branches. |

These notes contain original summaries and source links, not copies of Microsoft articles. The [local reference index](./reference/README.md) lists the remaining research by implementation dependency.

Not checked against Azure DevOps itself:

- All expression behavior, including the documented conversions and case-insensitive comparisons above, still lacks server conformance cases.
- Whether the Preview API can expand templates from a repository the calling user cannot read.

Documentation describes intent. Before code depends on a behavior, confirm it with a corpus case.
