# Test file specification

This document defines the proposed YAML that a user writes to test a pipeline or template. Start with [Hello, world](./README.md#hello-world) if this is your first visit.

**Status:** Proposed. All examples are illustrative. This is a reviewable consumer contract, not an implementation or a finalized schema.

## File shape

One YAML document contains a nonempty `tests` sequence. Each item describes one independent compilation and its checks.

```yaml
tests:
- test: Production includes the publish step
  template: publish.yml
  parameters:
    publish: true
  variables:
    Build.Reason: Manual
  expect:
    steps:
    - name: Publish
  assert:
  - eq(length(select(result.steps, 'name', 'Publish')), 1)
```

This format belongs to the toolkit. Azure DevOps does not run these test files.

## Test fields

| Field | Required | Proposed contract |
| --- | --- | --- |
| `test` | Yes | A nonempty descriptive string, unique within this file. |
| `template` | Yes | A nonempty file path to the pipeline or template under test. The name covers whole pipelines too. |
| `parameters` | No | A mapping of parameter names to concrete YAML values. Omitted means no supplied values; declared defaults still apply. |
| `variables` | No | Explicit compile-time strings in mapping form or `name`/`value` sequence form. Omitted means no caller-supplied variables. |
| `expectCompilation` | No | Expected compilation outcome and diagnostics. Omitted means successful compilation is required. |
| `expect` | No | A nonempty partial mapping of the compiled result, using [matching rules](./assertions.md#pipeline-shaped-expectations). |
| `assert` | No | A sequence of expression strings. Every expression must return the Boolean value true. |

Absent `expect` and `assert` is a valid compile-only test. An empty `assert` sequence adds no checks. `null` is not a substitute for an omitted field.

Unknown top-level or test fields, duplicate YAML keys, incorrect field types, and duplicate test names are test-definition errors. Report them instead of silently ignoring them. Test names are compared as case-sensitive strings. An invalid definition cannot satisfy an expected compilation failure.

There is no `kind` or equivalent type selector. The compiler reads the target's root sections as described in [entry-point recognition](../compiler/README.md#entry-point-recognition). Optional `parameters` describes inputs, not the target's structural type.

## Inputs and paths

Relative `template` paths are relative to the test file, not the terminal's current directory. Absolute host paths may be supplied where the host permits them. All reads remain subject to the [resolver's path boundaries](../security.md).

Inside pipeline YAML, a leading `/` means the repository root, not an absolute host path. Nested template paths follow the [compiler's rules](../compiler/README.md).

`parameters` uses concrete YAML values, such as strings, booleans, numbers, mappings, and sequences. The target's parameter declarations determine whether those values are valid.

Both proposed `variables` forms use the familiar pipeline notation:

```yaml
variables:
  Build.Reason: Manual
  releaseLabel: "2026"
```

```yaml
variables:
- name: Build.Reason
  value: Manual
- name: releaseLabel
  value: "2026"
```

Variable values must be strings. Quote numbers and Boolean-looking values when you mean variable text. Sequence entries in this first draft accept only `name` and `value`; duplicate supplied names are invalid.

Test-level variable templates and variable groups are not part of this draft. The pipeline under test can still include local variable templates. The test runner never fetches group values.

Caller-variable precedence when YAML declares the same name is a [review gate](#review-gates). Examples deliberately avoid that collision rather than imply an unapproved override rule.

Repository mappings are host-supplied resolver inputs, as described in [external templates](../external-templates.md). Their configuration and stub syntax remain separate open designs; no inline mapping or stub keywords are introduced here.

## The result available to assertions

`result` is a read-only view of the expanded YAML data. It excludes diagnostics, file origins, and other compiler bookkeeping.

| Expanded target root | Example target | Available data at the result root |
| --- | --- | --- |
| `stages` | A stages template or a pipeline with stages. | `result.stages`, without an invented outer pipeline. |
| `jobs` | A jobs template or a shorthand pipeline with jobs. | `result.jobs`, without an invented stage. |
| `steps` | A steps template or a shorthand pipeline with steps. | `result.steps`, without an invented job. |
| `variables` without an executable root | A standalone variables template. | `result.variables`, preserving its expanded mapping or sequence form. |
| Root supplied through `extends` | A pipeline that extends another file. | The root produced by expanding that file: for example, `result.jobs` or `result.stages`. |

Parameter declarations are compiler inputs, not executable output nodes in this view. Other expanded pipeline properties remain available as data.

The same `steps` or `jobs` document can serve as a template or a shorthand pipeline. That distinction does not change the assertion root. The runner must not guess from its filename, test expectations, or a pipeline-only keyword and insert wrappers.

The runner does not recursively search for stages, jobs, or steps. `result.steps` means a root-level steps collection, not every step in a staged pipeline. For a staged pipeline, select the containing stage and job first.

Variables alongside `steps`, `jobs`, or `stages` remain available under `result.variables` as well; they do not turn the document into a variables-only target. Mapping variables use property access. For sequence-form declarations, use selection helpers and the declaration's `value` property.

For literal stage/job dependencies, this draft proposes a consistent `dependsOn` sequence in the result. A scalar becomes a one-item sequence. Explicit `[]` stays empty. Omitted dependencies use the compiler's proposed defaults. This is representation normalization, not dependency execution or a transitive-closure calculation.

Steps remain in their written form. In particular, `script` is not rewritten into a task. Deployment lifecycle hooks keep their nesting; there is no invented flat steps list for a deployment job.

## Compilation expectations

```yaml
expectCompilation:
  outcome: failure
  errors:
  - code: missing-required-parameter
```

| Field | Proposed contract |
| --- | --- |
| `outcome` | Required when `expectCompilation` is present: `success` or `failure`. |
| `errors` | Required and nonempty for `failure`; forbidden for `success`. Lists the exact expected error codes, including repeated occurrences. |
| `warnings` | Optional list of exact expected warning codes. Omission reports warnings without making them a test failure. `[]` requires no warnings. |

Each diagnostic list item is a mapping with only a nonempty `code` string. Codes proposed for the examples are defined in the [assertion catalog](./assertions.md#compilation-and-diagnostic-checks).

Error-code and warning-code lists match by occurrence count, regardless of order. An unrelated extra error cannot be hidden by one matching error. Message text is not part of this draft's diagnostic-matching syntax.

With `outcome: failure`, `expect` and `assert` are forbidden. There is no successful output to inspect.

## Test lifecycle

1. Validate the test definition and required host inputs.
2. Compile the target with fresh parameters, variable context, and resolver state for this test.
3. Compare compilation outcome and any explicit diagnostic expectations.
4. If compilation succeeded as expected, evaluate every `expect` and `assert` check against that result.
5. Report pass or failure, plus warnings and any checks that could not be evaluated.

Every test is isolated. Compilation output and variable changes do not flow from one test into the next. A runner may share immutable file content, but not one test's bound context.

Missing or unreadable test files, invalid definitions, missing host configuration, resource-limit aborts, and internal tool errors are runner failures. They never count as an expected compiler diagnostic. A missing included template reported by the compiler is different and can be tested using its specific diagnostic code.

A failed compilation with no expected failure fails the test and leaves structural checks unevaluated. A false assertion or assertion-evaluation error fails the test. Do not silently skip a broken check or turn it into false.

## File naming and discovery

Proposed names are `*.tests.yml` or `*.tests.yaml`, commonly next to the target. Names are a convention, not a condition for validity.

This draft requires the caller to supply explicit test-file paths. Recursive discovery, directory defaults, command-line flags, output formats, and process exit codes remain part of the future [CLI contract](../cli/README.md). Nothing searches the filesystem from the compiler core.

## Review gates

| Topic | What remains to approve or specify |
| --- | --- |
| YAML syntax | Parser dialect and support for aliases, tags, and multiple documents. This draft requires one document and does not rely on those extra features. |
| Caller-variable collisions | Precedence relative to root, stage, job, and template variables, including case-variant names. |
| Result normalization | The proposed dependency-list representation and default dependencies in the detected structure; no implicit stage/job wrappers. |
| Diagnostic identity | Stable compiler codes and their attachment to specific parameters or source nodes. |
| Extended matching | Whether a later version needs exact-object mode or order assertions beyond positional expressions. |
| Test generation | No `${{ each }}`, `${{ if }}`, fixture inheritance, or test-matrix expansion is proposed for the initial test file. |

The previous guide suggested reusing template expansion to generate tests. This draft defers that idea: keeping expected data independent of the compiler reduces the risk of generating the same mistake on both sides.

The harness does not template-expand test metadata or expectations. Values under `expect` are literal expected data; `${{ }}` appearing there is text. Expressions are evaluated only under `assert`. These rules do not change expression processing inside the pipeline under test.
