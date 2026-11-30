# Variable reference notes

These notes cover the platform facts needed to bind compile-time variables and construct test inputs. They do not define new toolkit precedence rules.

**Checked:** 2026-11-30, Services view. Sources: [Define variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops), [Expressions](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/expressions?view=azure-devops), and [Use predefined variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops). No server cases were run.

## Binding facts

| Topic | Documented fact | Boundary for this toolkit |
| --- | --- | --- |
| Value type | Pipeline variables are strings; parameters carry typed values. | Do not silently treat variable text such as `'false'` as a typed Boolean. |
| YAML scope | Job-level variables override stage-level variables, which override root-level variables. | Confirm compile-time visibility at template boundaries before coding the binder. |
| Processing order | Expression-backed YAML variable declarations should appear in dependency order. UI-defined expression variables have no guaranteed evaluation order. | Do not design an unrestricted dependency solver from these examples. The toolkit does not read pipeline UI settings. |
| Definition forms | Variables may use mapping form or a sequence of named values, groups, and template references. | Resolve local variable templates; no server lookup for groups. |
| Dotted names | A period in a variable name requires bracket access rather than one dot-access identifier. | `variables['Build.Reason']` addresses the full name. |
| Mutation | Script-time changes do not change values already expanded through template expressions. | Do not process logging commands, environment variables, or task output as compiler input. |

The three syntaxes and their toolkit treatment are documented in the [compiler guide](../compiler/README.md). Missing compile-time values follow the [validator policy](../validator/README.md).

## Predefined-variable availability

Microsoft's variable tables have an availability column for templates. A predefined name is not automatically usable at compile time merely because it exists during a run.

The following is a representative checked subset, not a full catalog or a proposed enforced allowlist:

| Availability in the reviewed template tables | Names | Test guidance |
| --- | --- | --- |
| Yes | `Build.Reason`, `Build.SourceBranch`, `Build.SourceBranchName` | Supply scenario-specific strings. Do not infer them from the local Git checkout. |
| Yes | `Build.Repository.Name`, `Build.SourceVersion` | Supply values when the template reads them. Do not derive repository metadata automatically. |
| Yes | `System.TeamProject`, `System.CollectionUri` | Use invented, non-sensitive example values. No organization lookup is needed. |
| No | `Build.BuildId`, `Build.BuildNumber`, `Build.SourcesDirectory` | These names are not evidence of template-time availability. Keep runtime references literal. |
| No | `System.JobId`, `System.JobName`, `System.StageName` | Do not manufacture runtime identities from the expanded model. |

The availability flag does not mean a variable has a value in every scenario. The toolkit's existing design requires callers to provide compile-time context; it does not recreate a server or agent environment.

The policy for a caller explicitly supplying a runtime-only predefined name is not settled. Whether to warn or restrict such inputs needs an owner proposal, not an inferred allowlist.

## Remaining cases

| Question | What still needs to be established |
| --- | --- |
| Test input versus YAML definitions | Where caller-supplied values sit relative to root, stage, job, and template declarations. This is partly a toolkit policy. |
| Template boundaries | Visibility and ordering across includes, `extends`, variable templates, and conditional variable insertion. |
| Duplicate and case-variant names | Collision rules, case sensitivity, repeated sequence declarations, and any read-only behavior. |
| Missing versus explicit empty | When lookup null becomes text, and how to emit one useful warning without warning on explicitly supplied empty text. |
| Complete predefined list | Extract names and template-availability flags for the selected compatibility target only when implementing availability checks. |
| Variable groups | Verify compile-time visibility with synthetic cases before asserting blanket platform behavior. Local execution must never fetch group values. |

Reserved variable prefixes affect task and script availability in the platform documentation. That runtime restriction is not automatically a compile-time validation rule.
