# Local platform reference

Use these focused notes before fetching Microsoft documentation. They summarize facts needed by this project, with source links and known gaps.

**Checked:** 2026-11-30 against Microsoft Learn, using the `azure-devops` or `azure-pipelines` Services view. These are original summaries, not mirrored articles or a complete platform specification. The toolkit's compatibility target remains Q-01 in [decisions.md](../decisions.md).

## Read only the relevant topic

| Working on | Local starting point | Coverage |
| --- | --- | --- |
| Expression parsing, functions, or conversion | [Expressions](./expressions.md) | Syntax, function inventory, conversion rules, and ambiguities. |
| Variable binding or test context | [Variables](./variables.md) | Scope, processing order, representative predefined-variable availability, and unresolved precedence. |
| Parameters or template expansion | [Templates and parameters](./templates.md) | Binding, insertion, iteration, and conformance cases still needed. |
| YAML shapes and structural validation | [Schema inventory](../validator/schema.md) | Sources, shape families, editor-schema limitations, and extraction backlog. |
| External template paths and local files | [External templates](../external-templates.md) and [compiler](../compiler/README.md) | Resolver design and previously verified path rules. |
| Runtime boundaries | [Scope](../scope.md) | What must remain literal or otherwise unevaluated. |
| Server-observed behavior or optional Preview API use | [Conformance](../conformance.md) | Evidence status and the proposed oracle. |

This folder records platform facts. Component guides describe toolkit behavior; [decisions.md](../decisions.md) records owner decisions. If a source disagrees with a decision, raise the conflict rather than silently changing the product.

## Local-first research workflow

1. Read the relevant note or section, not this entire folder.
2. Reuse its checked facts and source links. Do not fetch a page again only to restate a covered fact.
3. Go online when a required detail is missing, sources conflict, the selected compatibility target differs, or a refresh is requested.
4. Fetch only the relevant source sections. Update the local note, checked date, and [verification record](../conformance.md) in the same change.
5. Keep unresolved behavior marked unverified. If offline, report the gap rather than guessing.

An article's checked date is evidence of review, not a guarantee that it is still current. No automatic refresh interval or documentation download mechanism is defined.

## Remaining documentation work

The notes reduce repeat lookups; they do not finish the language specification.

| Priority | Missing detail | Source to consult when needed | Completion criterion |
| --- | --- | --- | --- |
| Before parser selection | YAML dialect, tags, aliases, duplicate keys, scalar resolution, and source-order behavior. | Official syntax guidance reached through the [YAML schema index](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/?view=azure-pipelines), then conformance cases where unspecified. | Record supported behavior explicitly. Do not assume a generic YAML parser matches Azure DevOps. |
| Before expression implementation | Full grammar, evaluation order, numeric limits, indexing failures, Unicode behavior, and formatting details. | [Expressions](./expressions.md#ambiguities-and-required-cases) and its cited sources. | Turn each supported rule into a small conformance case; resolve conflicting descriptions. |
| Before context binding | Complete predefined-variable availability for the selected target; test-input precedence and template-variable scope. | [Variables](./variables.md#remaining-cases) and its cited sources. | Separate documented platform behavior from toolkit-only input policy. |
| Before structural validation | Property-level shapes, permitted expression locations, identifiers, and unknown-key rules. | [Schema inventory](../validator/schema.md). | Decide Q-09 and record source evidence per supported constraint. |
| Before normalization | Dependency defaults and treatment of deployment-hook steps within the preserved structural root. | [Pipeline](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/pipeline?view=azure-pipelines), [stages](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/stages?view=azure-devops), and [jobs](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/phases?view=azure-devops), then conformance cases. | Verify defaults and preserve explicit empty dependencies without inventing stage/job wrappers. |
| Before corpus capture | Preview API errors, permissions for cross-repository expansion, and reproducible request context. | [Conformance](../conformance.md). | Capture synthetic cases with provenance; no production pipelines or credentials. |

There is no need to collect task catalogs, agent execution instructions, service-connection authorization rules, or runtime status documentation for the current compiler.
