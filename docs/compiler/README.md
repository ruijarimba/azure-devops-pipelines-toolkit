# Compiler

> Status: draft. This describes the intended behavior of the compiler. Nothing is implemented yet.

Start with a pipeline or a variables, stages, jobs, or steps template. The compiler binds your parameters, resolves included templates, and produces the expanded YAML for those inputs. For references such as `build.yml@shared`, see [external template resolution](../external-templates.md).

Of the three expression syntaxes, **only `${{ }}` is evaluated**. See the [validator](../validator/README.md) for missing inputs and other compilation diagnostics.

For platform evidence behind this design, start with the focused [local reference notes](../reference/README.md). They separate documented facts from unresolved behavior.

## Entry-point recognition

The toolkit recognizes an entry point from its YAML content. Tests do not declare a separate type. An optional `parameters` section declares inputs; it is not the discriminator.

| Root content | Recognition |
| --- | --- |
| `steps` | A steps body, whether used as a template or a shorthand pipeline. |
| `jobs` | A jobs body, whether used as a template or a shorthand pipeline. |
| `stages` | A stages body, whether used as a template or a whole pipeline. |
| `variables`, with none of the executable roots above | A variables body that can be compiled and tested on its own. |
| `extends` | Resolve and expand the referenced file to obtain the body. Preserve the resulting root rather than assuming it contains stages. |

`variables` can accompany an executable root without changing its recognition. The result can expose both sections. A template's inclusion site also supplies its expected context; an incompatible included body must be reported rather than reclassified.

Preserving the structural root avoids needing to distinguish identical template and shorthand-pipeline YAML. Neither the filename nor the assertions determine the type.

Proposed edge handling: conflicting executable roots, an incompatible inclusion context, or a document with only `parameters` and no recognizable body produces a compilation error. Empty collections still identify a body. Detailed acceptance rules and diagnostic codes need conformance coverage; this is a toolkit contract, not a claim that Azure DevOps exposes such a detection API.

## The three expression syntaxes

| Syntax | Name | When Azure DevOps resolves it | What the compiler does |
| --- | --- | --- | --- |
| `${{ variables.myVar }}` | Template expression | Compile time | Evaluates it. |
| `$(myVar)` | Macro | Runtime, just before a step runs | Keeps the literal text. No diagnostic. |
| `$[ variables.myVar ]` | Runtime expression | Runtime | Keeps the literal text. No diagnostic. |

Consequences:

- Variables supplied by a test feed `${{ }}` expressions only. They are never substituted into `$( )` or `$[ ]`, because that would simulate runtime.
- Assertions compare against literal text, for example that a step input contains `$(myVar)`.
- A variable defined as `$(Build.SourcesDirectory)/out` and read with `${{ variables.path }}` yields that literal string. This is correct: Azure DevOps resolves the macro later.

## Compile-time context

| Context | Source |
| --- | --- |
| `parameters` | Values passed to the entry point by the test or caller, plus defaults declared in the file. |
| `variables` | Variables defined statically in the YAML, plus values supplied by the test or caller. |

Predefined variables that Azure DevOps makes available at compile time (for example `Build.Reason` or `Build.SourceBranch`) have no built-in value. The test must supply them.

## Template features the compiler must handle

| Feature | Notes |
| --- | --- |
| Includes templates | `template:` under `stages`, `jobs`, `steps` and `variables`. |
| Extends templates | `extends:` with `template:` and `parameters:`. |
| Conditional insertion | `${{ if }}`, `${{ elseif }}`, `${{ else }}`. |
| Iteration | `${{ each }}` over sequences and mappings. |
| Insertion | Sequence flattening, and `${{ insert }}` into mappings. |
| Typed parameters | `string`, `number`, `boolean`, `object`, `step`, `stepList`, `job`, `jobList`, `deployment`, `deploymentList`, `stage`, `stageList`. `stringList` exists for pipelines but is not available in templates. |
| `templateContext` | Extra properties on items of a `jobList`, `deploymentList` or `stageList` parameter. |
| Expression functions | The general expression functions and the template expression functions (`format`, `coalesce`, and others). |
| Template paths | Relative to the including file, or from the repository root when the path starts with `/`. `@alias` selects another repository and `@self` the repository of the original pipeline. |

Azure DevOps limits a pipeline to 100 included YAML files, 100 levels of template nesting and 20 MB of memory while parsing. Whether this tool enforces the same limits is an open question.

## Normalization

The expanded result preserves its detected structural root. No stage or job wrappers are invented for a root-level `jobs` or `steps` body. Proposed remaining normalization:

- Apply the default `dependsOn`: a stage depends on the stage before it, and jobs have no dependencies unless declared.
- Leave steps as written. Shortcuts such as `script:` or `bash:` are not rewritten into their task form.

The proposed [test result contract](../unit-testing/test-file.md#the-result-available-to-assertions) adds consistent sequence representation for literal stage/job dependencies. These dependency details still need review before implementation; they do not change the root.

## Features that are only partly compile-time

| Feature | Treatment |
| --- | --- |
| `condition:` | Kept as text. Assertable as a string, never evaluated. |
| `strategy.matrix` | A literal matrix is compile-time data. A matrix given as a runtime expression is kept as text. |
| `dependsOn` | Compile-time data once `${{ }}` is expanded. |
| A compile-time `if` that compares a value containing `$( )` | Compares the unexpanded text, which is almost always a mistake. An optional warning is under consideration. |
| Decorators, required templates, task input validation | Depend on organization state. Out of scope. |
